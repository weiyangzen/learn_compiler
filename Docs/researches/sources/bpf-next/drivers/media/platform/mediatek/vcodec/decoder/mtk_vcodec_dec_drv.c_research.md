# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_drv.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_drv.c`
- Purpose: platform driver for decoder main devices; owns firmware selection, register/IRQ/clock resources, V4L2 registration, context open/release, and optional child-subdevice population.
- Important symbols: `mtk_vcodec_get_reg_bases()` supports two DT register layouts (legacy direct MMIO vs syscon-backed `vdecsys`); `fops_vcodec_open()` allocates contexts, loads firmware on first open, and seeds defaults; `mtk_vcodec_probe()` ties together firmware, PM, workqueues, video device, mem2mem device, media controller, and debugfs.
- Dependencies/integration: runtime-selects firmware transport by DT property (`mediatek,vpu` or `mediatek,scp`), uses pdata from `of_match_table`, and optionally populates child hardware nodes for LAT/core architectures.
- Risks/study notes: probe/remove branching is complex due to stateful/stateless and child-device variants; `of_property_read_u32()` is used only as presence test for phandles; failure cleanup must balance both media-controller and plain-M2M cases.
