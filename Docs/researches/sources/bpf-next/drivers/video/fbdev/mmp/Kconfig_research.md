# Research: sources/bpf-next/drivers/video/fbdev/mmp/Kconfig

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mmp/Kconfig`
Top-level configuration entry for the Marvell MMP display subsystem, gated by `CPU_PXA910 || CPU_MMP2 || COMPILE_TEST`. Its integration role is to expose one tristate `MMP_DISP` and then include the hardware, panel, and framebuffer submenus.
