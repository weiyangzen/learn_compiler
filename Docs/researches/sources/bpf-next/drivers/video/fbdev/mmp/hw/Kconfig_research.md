# Research: sources/bpf-next/drivers/video/fbdev/mmp/hw/Kconfig

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mmp/hw/Kconfig`
Hardware-controller Kconfig for the MMP subsystem. `MMP_DISP_CONTROLLER` enables the display controller backend, while `MMP_DISP_SPI` optionally enables the controller-integrated SPI master used by some panels; dependencies ensure clock/MMIO support and matching CPUs.
