# Research: sources/bpf-next/include/linux/omapfb.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/omapfb.h`
- OMAP framebuffer platform-data header.
- Important symbols/config: `struct omap_lcd_config`, `struct omapfb_platform_data`, and `omapfb_set_lcd_config()`. It imports UAPI definitions from `uapi/linux/omapfb.h`.
- Dependencies/integration: board/platform code uses this to seed display controller/panel identity and GPIO/data-line configuration.
- Risks/study notes: fixed-size `panel_name` / `ctrl_name` arrays imply legacy string ABI constraints.
