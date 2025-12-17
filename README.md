# 🚦 Intelligent Traffic Analytics System (Monocular Video)

## Overview

This project implements an end-to-end computer vision system that extracts actionable traffic intelligence from a single fixed camera video.
The system performs vehicle detection, multi-object tracking, event-based counting, speed estimation, and traffic flow analytics using classical CV + deep learning models.

The focus is **system-level reasoning over time**, not just frame-level detection.

## Key Capabilities

- Vehicle detection using YOLO (pretrained COCO)
- Multi-object tracking using Kalman filtering
- Event-based vehicle counting (robust to ID instability)
- Approximate speed estimation from motion states
- Directional traffic flow analysis
- Aggregated traffic statistics (count, flow rate, speed)

## Motivation

Most beginner CV projects stop at detecting cars.
This project goes further by answering real traffic questions:

- How many vehicles passed this point?
- What is the traffic flow rate?
- How fast are vehicles moving (relative speed)?
- How can we reason about motion using noisy detections?

The project is designed to reflect real-world constraints:

- Monocular camera
- No camera calibration
- Imperfect tracking IDs
- Perspective distortion

## System Architecture

### High-Level Pipeline

```
Input Video
    ↓
┌─────────────────┐
│  Video Reader   │
└─────────────────┘
    ↓
┌─────────────────┐
│ Vehicle Detect. │
│(YOLOv4-Tiny)    │
└─────────────────┘
    ↓
┌─────────────────┐
│ Object Tracking │
│(Kalman Filter)  │
└─────────────────┘
    ↓
┌──────────────────────────┐
│ Event-Based Logic Layer  │
│ - Line crossing detec.   │
│ - Temporal debouncing    │
└──────────────────────────┘
    ↓
┌──────────────────────────┐
│ Motion Analytics         │
│ - Speed estimation       │
│ - Direction inference    │
└──────────────────────────┘
    ↓
┌──────────────────────────┐
│ Aggregation & Reporting  │
│ - Vehicle count          │
│ - Flow rate              │
│ - Avg/max speed          │
└──────────────────────────┘
```

## Detailed Component Breakdown

### 1. Vehicle Detection

- **Model:** YOLOv4-Tiny (COCO)
- **Classes used:** car, truck, bus, motorbike
- **Purpose:** Localize vehicles in each frame

### 2. Multi-Object Tracking

- **Tracker:** multiObjectTracker with Kalman filters
- **State vector:** `[x, y, vx, vy]`
- **Purpose:**
  - Smooth noisy detections
  - Estimate motion (velocity)
  - Maintain temporal continuity

Tracking IDs are not assumed stable and are not used directly for counting.

### 3. Event-Based Vehicle Counting

Counting is triggered when:
- Vehicle centroid crosses a virtual vertical line
- Vehicle is moving (velocity threshold)
- Temporal cooldown prevents duplicate counts

This design avoids:
- Double counting
- ID switching errors
- Frame-based overcounting

### 4. Speed Estimation

Speed is derived from the Kalman velocity state

**Conversion:** pixels/frame → pixels/sec → meters/sec → km/h

Uses an approximate pixel-to-meter scale

⚠️ **Important:** Speed values are relative estimates, not enforcement-grade measurements.

### 5. Traffic Statistics

The system reports:
- Total vehicle count
- Directional flow (Left → Right, Right → Left)
- Vehicles per minute
- Average and maximum speed

These metrics are computed after processing the entire video, not per frame.

## Example Output

```
===== FINAL TRAFFIC STATS =====
Total vehicles: 44
Left → Right: 44
Right → Left: 0
Flow rate: 42.6 vehicles/min
Average speed: 145.3 km/h
```

## Assumptions

- Single fixed camera
- Traffic motion is predominantly horizontal
- No camera calibration or homography
- Pixel-to-meter scale is approximate
- Speed is used for relative analysis, not legal measurement

## Limitations

- Absolute speed is not metrically accurate
- Perspective distortion affects distant vehicles
- Tracking IDs may change across frames
- Works best on highway-style scenes

These limitations are explicitly acknowledged and handled in system design.

## Why This Project Matters

This project demonstrates:
- Temporal reasoning beyond frame-level CV
- Robust system design under imperfect conditions
- Practical engineering trade-offs
- Understanding of real-world deployment constraints

It reflects how CV systems are actually built, not textbook demos.

## Technologies Used

- MATLAB
- Computer Vision Toolbox
- YOLOv4-Tiny
- Kalman Filtering
- Multi-Object Tracking

## Future Improvements

- Camera calibration / homography-based speed
- Lane-wise analytics
- Congestion detection
- Multi-camera fusion
- Appearance-based re-identification

## Author

**Vasu Agrawal**  
Computer Vision / Machine Learning Engineer

