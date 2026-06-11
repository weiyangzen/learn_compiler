# Research: sources/bpf-next/drivers/media/platform/xilinx/Makefile

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/platform/xilinx/Makefile`
- Purpose: object composition for the Xilinx media stack.
- Important symbols: `xilinx-video-objs += xilinx-dma.o xilinx-vip.o xilinx-vipp.o`; standalone modules for `xilinx-csi2rxss.o`, `xilinx-tpg.o`, `xilinx-vtc.o`.
- Integration/risk/study notes: `CONFIG_VIDEO_XILINX` builds the composite core plus shared helpers; other IP blocks are separate subdev drivers and depend on that shared base only indirectly through headers/APIs.
