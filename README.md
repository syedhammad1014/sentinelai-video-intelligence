# SentinelAI — Real-Time Video Intelligence Platform

![SentinelAI poster](poster.jpg)
*Poster is illustrative; all numbers below are from the real run in `results/metrics.json`.*

**Video in → operational intelligence out.** SentinelAI combines YOLOv8 detection,
ByteTrack multi-object tracking and a transparent event engine to turn raw
traffic/CCTV video into direction-wise counts, zone analytics, stopped-vehicle
and congestion events, a scene risk score and an auto-generated incident report —
served through a FastAPI API.

Built by **Syed Hammad Ali** — Artificial Intelligence Engineer
(ML • Deep Learning • Computer Vision • NLP • Generative AI), CS @ UET Mardan.

## Real results (39 s traffic-intersection video, 1280×720, 30 fps)

Run: YOLOv8s + ByteTrack, conf 0.30, imgsz 640, CPU.

| Metric | Result |
|---|---|
| Frames processed | 1,170 |
| Total detections | 13,713 |
| Avg / peak objects per frame | 11.72 / 24 |
| Cars / persons / motorcycles / buses / trucks | 5,458 / 3,210 / 1,002 / 919 / 519 |
| Line crossings | **184** (106 away from camera, 78 toward) |
| Monitored-zone entries | 429 |
| Stopped-vehicle events | 9 |
| Congestion events | 37 |
| Scene risk | HIGH (100/100, heuristic) |
| Processing speed | 2.3 FPS on CPU (GPU recommended for live) |
| Automated tests | **13/13 passing** |

Annotated demo: `results/sentinelai_demo.mp4` (39 s) •
Screenshot: `results/demo_screenshot.jpg` •
Chart: `results/results_chart.png` •
Report: `results/incident_report.txt`

> Auto incident report: "SentinelAI analysed 1170 frames and detected 13,713
> objects (avg 11.72/frame, peak 24)… 184 tracked objects crossed the counting
> line (106 away, 78 toward). The monitored zone recorded 429 entries, 9
> stopped-vehicle events and 37 congestion events. Scene risk: HIGH."

## Architecture

```
video ─▶ YOLOv8 ─▶ ByteTrack ─▶ SentinelEngine ─▶ events / counts / risk
                                      │                     │
                                      └────▶ incident report (NLP summary)
FastAPI:  POST /analyze  (tracked detections JSON ─▶ summary + events + report)
          GET  /health
```

- `app/engine.py` — pure, unit-tested event logic (crossings, zones, stopped,
  congestion, speed, risk, report). No ML dependency.
- `app/main.py` — FastAPI service.
- `scripts/run_video.py` — end-to-end real-video pipeline → annotated MP4,
  `metrics.json`, chart, incident report.
- `tests/` — 13 pytest tests (engine + API).

## Quick start

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload          # API on :8000, docs at /docs
python scripts/run_video.py --source traffic.mp4 --weights yolov8s.pt
pip install -r requirements-dev.txt && pytest -q
docker build -t sentinelai . && docker run -p 8000:8000 sentinelai
```

## Honest limitations

- Unique track IDs (988) overestimate real objects — ID switches under occlusion.
- Speed is pixels/second (uncalibrated), not km/h; calibrate per camera for km/h.
- COCO classes only: rickshaws are labelled "motorcycle"; rare false positives
  (e.g. 4 "elephant") appear in raw counts and are disclosed, not hidden.
- Risk score is a transparent heuristic, not a trained safety model.
- 2.3 FPS on this CPU; use a GPU / TensorRT for true real-time deployment.

## Use cases

Smart-traffic counting, campus/warehouse zone monitoring, congestion alerts,
stopped-vehicle detection, and automated incident reporting for operators.
