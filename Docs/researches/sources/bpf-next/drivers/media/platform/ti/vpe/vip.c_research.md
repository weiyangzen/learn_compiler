# Research: sources/bpf-next/drivers/media/platform/ti/vpe/vip.c

Source group: `group-002223-6165a0a38da3`
Grouped report: `Docs/researches/groups/group-002223-6165a0a38da3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/vpe/vip.c`
- Purpose: TI VIP capture driver exposing V4L2 capture nodes per discovered subdevice/port; it owns parser/scaler/CSC/VPDMA programming, vb2 queueing, async subdev binding, and slice/port-level resource arbitration.
- Important symbols/configuration: `vip_formats[]` maps V4L2 fourcc + media-bus code to `vpdma_*_fmts`; `srce_info[]` maps logical stream sources to raw VPDMA channels; `vip_mmr_adb` is the shadow-register payload used for scaler/CSC config descriptors; `FLAG_*` and `VIP_*_DATA_SELECT` drive datapath routing.
- Dependencies/integration: heavy use of V4L2 core (`v4l2_subdev_call`, async notifier, vb2), TI helper blocks from `vip.h`/`vpdma.h`/`sc.h`/`csc.h`, runtime PM, DT graph endpoints, and syscon/regmap for pixel-clock inversion; probe waits for VPDMA firmware callback before creating ports/streams.
- Risks/study notes: format negotiation is tightly coupled to downstream hardware availability (`allocate_scaler`, `allocate_csc`) and bus type; RAW8 is handled by pretending to use YUV422 and halving parser/DMA width, so size math is easy to break; overflow recovery is elaborate and stateful (`vip_overflow_recovery_work`); `fourcc_to_str()` uses a static buffer, fine for debug but not reentrant-safe.
