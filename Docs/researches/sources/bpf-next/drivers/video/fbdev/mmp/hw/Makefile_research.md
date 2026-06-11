# Research: sources/bpf-next/drivers/video/fbdev/mmp/hw/Makefile

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mmp/hw/Makefile`
Build file for MMP hardware support. It always builds `mmp_ctrl.o` under `CONFIG_MMP_DISP_CONTROLLER` and conditionally adds `mmp_spi.o` under `CONFIG_MMP_DISP_SPI`.
