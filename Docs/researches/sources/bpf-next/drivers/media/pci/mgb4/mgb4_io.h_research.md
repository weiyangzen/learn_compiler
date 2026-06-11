# Research: sources/bpf-next/drivers/media/pci/mgb4/mgb4_io.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_io.h`
- **Purpose/integration:** Small shared helpers/constants for the video path: register-encoded error sentinel values, `MGB4_PERIOD()` timing macro, `mgb4_frame_buffer` wrapper, capability helpers `has_yuv*()`, and `pixel_size()` for DV timings.
- **Risks/study notes:** `pixel_size()` is actually total frame pixel count, not bytes-per-pixel, so the name is slightly misleading. The error sentinel range documents hardware queue semantics used by VIN/VOUT DMA workers.
