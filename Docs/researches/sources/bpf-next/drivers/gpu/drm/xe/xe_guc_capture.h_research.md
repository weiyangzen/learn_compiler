# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_capture.h

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_capture.h`
- Public capture interface covering list generation, processing, manual capture, snapshot printing, and match/lock helpers for exec queues.
- Important inline conversions are `xe_guc_class_to_capture_class()` and `xe_engine_class_to_guc_capture_class()`, which normalize GuC and Xe engine classes into capture-list classes.
- This header is the routing layer between GuC/log/ADS/devcoredump code and the large capture implementation.
