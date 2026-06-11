# Research: sources/bpf-next/drivers/video/fbdev/mmp/hw/mmp_ctrl.c

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mmp/hw/mmp_ctrl.c`
Implements the MMP display controller backend: IRQ handling, pixel-format-to-register encoding, overlay window/address/onoff operations, path enable/disable and mode programming, controller/path defaults, and platform-device probe that registers paths into the common core. Important symbols are `fmt_to_reg`, `overlay_set_win`, `overlay_set_onoff`, `path_set_mode`, `ctrl_set_default`, `path_init`, and `mmphw_probe`; it depends on the huge register map in `mmp_ctrl.h`, clocks, IRQs, and `mmp_register_path()`. Risks/study notes: mode programming is tightly coupled to register macros and platform config bits, naming is slightly confusing in places (`dsi_rbswap` initialized from `link_config` in `path_set_mode`), and the visible driver likewise lacks an explicit remove path.
