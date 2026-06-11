# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_pm.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_pm.c`
- Purpose: decoder power/clock/IRQ sequencing for main and child hardware blocks, plus “inner racing” register save/restore support.
- Important symbols: `mtk_vcodec_init_dec_clk()` parses `clock-names`; `mtk_vcodec_dec_enable_hardware()`/`disable_hardware()` bracket decode access with mutex, PM/clock on/off, IRQ enable/disable, and optional racing-info load/store; helper paths handle LAT0/LAT_SOC coupling.
- Dependencies/integration: called from decode backend code not shown here; uses both main-device and subdevice PM containers depending on `is_subdev_supported`.
- Risks/study notes: hardware enable locks `dec_mutex[hw_idx]` directly, so callers must pair APIs correctly; “inner racing” support persists 132 registers at `VDEC_MISC + 0x100`, an opaque hardware-specific contract.
