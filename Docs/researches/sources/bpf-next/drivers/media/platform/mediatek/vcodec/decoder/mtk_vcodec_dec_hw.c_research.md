# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_hw.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_hw.c`
- Purpose: hardware-subdevice driver for decoder LAT/core blocks in parent-node architectures.
- Important symbols: `mtk_vdec_hw_match` maps compatibles to `enum mtk_vdec_hw_id`; `mtk_vdec_hw_prob_done()` checks that all DT-present hardware pieces have probed; `mtk_vdec_hw_irq_handler()` is the per-subdevice interrupt routine; `mtk_vdec_hw_probe()` registers PM, IRQ, and misc-region MMIO then exposes the subdevice back to the main decoder device.
- Dependencies/integration: only used when `mtk_vcodec_dec_drv.c` populates child nodes; shares `VDEC_HW_SYS` base with the main device and stores the rest locally.
- Risks/study notes: readiness check scans the whole DT for compatibles rather than only child nodes of the current device, so multi-instance topologies would merit caution.
