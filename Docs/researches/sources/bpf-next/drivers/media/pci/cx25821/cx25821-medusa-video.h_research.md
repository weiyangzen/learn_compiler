# Research: sources/bpf-next/drivers/media/pci/cx25821/cx25821-medusa-video.h

Source group: `group-002161-81f1565a5527`
Grouped report: `Docs/researches/groups/group-002161-81f1565a5527_research.md`

## `sources/bpf-next/drivers/media/pci/cx25821/cx25821-medusa-video.h`
Purpose: Medusa video-control constants for procamp ranges and defaults. Important symbols: `VIDEO_PROCAMP_MIN/MAX`, signed/unsigned byte ranges, default brightness/contrast/saturation/hue/sharpness. Dependencies/integration: used by Medusa control functions and V4L2 control setup. Risks/study: the procamp API is normalized to `0..10000` and then mapped into hardware byte fields.
