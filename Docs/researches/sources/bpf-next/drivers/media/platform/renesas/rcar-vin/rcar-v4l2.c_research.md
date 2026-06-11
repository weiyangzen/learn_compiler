# Research: sources/bpf-next/drivers/media/platform/renesas/rcar-vin/rcar-v4l2.c

Source group: `group-002202-7d4f2e6b5ce8`
Grouped report: `Docs/researches/groups/group-002202-7d4f2e6b5ce8_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rcar-vin/rcar-v4l2.c`
- Purpose: userspace-facing V4L2 video-node layer for VIN, covering format enumeration/validation, crop/compose controls, file operations, event subscription, and video-device registration.
- Important symbols: `rvin_formats[]` defines memory pixel formats; `rvin_format_from_pixel()` gates formats by SoC capability and channel ID; `rvin_format_align()` enforces width/alignment/size rules; `rvin_mc_validate_format()` validates the remote subdev format against requested capture format before streaming.
- Configuration/data: default capture format is YUYV 800x600 progressive SRGB. Selection ioctls expose crop and compose only when a scaler exists.
- Dependencies/integration: couples V4L2 ioctls/file ops to `rvin_dev` state, calls into media-controller pipeline power management, and forwards source events from upstream subdevs via `rvin_notify()`.
- Integration role: this is the policy layer seen by userspace. It converts between media-bus formats and capture pixel formats, owns default format state, and binds VB2/video-device ops to the lower-level DMA engine.
- Risks: format enumeration intentionally exposes conversion possibilities for YUV/RGB buses but raw paths are one-to-one only; misuse of crop/compose can fail due to hidden buffer-alignment requirements. `rvin_open()` acquires runtime PM before pipeline PM, so open/close ordering matters.
- Study notes: `rvin_mc_validate_format()` is the key correctness gate for start_streaming. Pair it with `rvin_setup()` in `rcar-dma.c` to understand which bus/pixel combinations are truly supported.
