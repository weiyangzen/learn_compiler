# Research: sources/bpf-next/drivers/video/fbdev/mmp/hw/mmp_ctrl.h

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mmp/hw/mmp_ctrl.h`
Massive hardware definition header for the MMP controller family, containing register layouts (`struct lcd_regs`, DSI/LVDS structs), bitfield macros, path/interrupt helpers, path/controller private structs, and inline helpers to map `mmp_path`/`mmp_overlay` objects back to MMIO bases. Its integration role is central: all MMP hardware code relies on these macros to synthesize register values and choose path-specific address spaces; study note: understanding `path_regs()`, `dma_ctrl()`, and interrupt-mask macros is the key to reading `mmp_ctrl.c`.
