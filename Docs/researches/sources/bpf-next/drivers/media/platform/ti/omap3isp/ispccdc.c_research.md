# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/ispccdc.c

Source group: `group-002220-de733026503a`
Grouped report: `Docs/researches/groups/group-002220-de733026503a_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispccdc.c`
Purpose: implementation of the CCDC capture front-end block, covering format negotiation, crop handling, bridge/sync configuration, memory output, LSC/FPC/clamp/black-comp/A-law controls, streaming state, and ISR-driven buffer progression.

Important symbols/configuration:
- `ccdc_fmts[]` enumerates supported sink media bus formats: grayscale, Bayer 8/10/12-bit, and YUYV/UYVY.
- LSC path is substantial: `ccdc_lsc_validate_config()`, `__ccdc_lsc_enable()`, `ccdc_lsc_config()`, `ccdc_lsc_isr()`, and request/free-queue machinery manage DMA-backed tables and reconfiguration at frame boundaries.
- `ccdc_configure()` programs bridge mode, sync polarity, Bayer pattern registers, crop/output formatter, video port, and memory write format based on active pad formats and pipeline routing.
- `ccdc_vd0_isr()` / `ccdc_vd1_isr()` implement frame-boundary state transitions, underrun recovery, singleshot emulation, and coordinated CCDC/LSC stopping.
- V4L2 subdev ops cover pad format/crop negotiation, private ioctl `VIDIOC_OMAP3ISP_CCDC_CFG`, and event subscription for `V4L2_EVENT_FRAME_SYNC`.

Dependencies/integration:
- Uses core services from `isp.c`/`isp.h`: SBL control, subclock control, bridge configuration, pipeline state, and buffer/video helpers.
- Tied to `isp_video` for memory-output queuing and to sensor/subdevice bus config for parallel-shift and BT.656 behavior.
- Registers as both a subdevice and a capture video node, and participates in media links to preview, resizer, H3A, histogram, and external input blocks.

Risks:
- LSC request lifecycle mixes workqueues, spinlocks, coherent DMA buffers, and frame-interrupt sequencing; this is a high-risk maintenance area.
- Stopping logic is multi-stage (`CCDC_STOP_*` plus `LSC_STATE_*`) and differs between BT.656 and external-sync modes.
- Format negotiation intentionally fakes some OF-pad YUV behavior to abstract bridge conversion; consumer expectations must match that abstraction.

Study notes:
- The most important mental model is that CCDC can output simultaneously to memory, preview path, and resizer, but the core currently restricts pipeline output combinations.
- `ccdc_try_format()` and `ccdc_try_crop()` define the user-visible pad contract; `ccdc_configure()` shows how that contract maps to registers.
