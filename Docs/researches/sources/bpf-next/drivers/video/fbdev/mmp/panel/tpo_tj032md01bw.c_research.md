# Research: sources/bpf-next/drivers/video/fbdev/mmp/panel/tpo_tj032md01bw.c

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mmp/panel/tpo_tj032md01bw.c`
SPI-driven active-panel driver for the TPO HVGA panel, with hardcoded init and poweroff command tables, a single advertised `mmp_mode`, and registration into the MMP core via `mmp_register_panel()`. Important symbols are `tpohvga_onoff`, `tpohvga_get_modelist`, `panel_tpohvga`, and `tpohvga_probe`; dependencies include platform data (`mmp_mach_panel_info`), SPI setup, and the MMP panel/path framework. Risks/study notes: it uses one global static `mmp_panel` instance and allocates `plat_data` without any visible remove/unregister path, so lifecycle cleanup is absent in this file.
