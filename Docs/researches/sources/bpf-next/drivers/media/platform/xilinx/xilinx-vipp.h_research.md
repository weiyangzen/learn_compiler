# Research: sources/bpf-next/drivers/media/platform/xilinx/xilinx-vipp.h

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-vipp.h`
- Purpose: small definition header for the Xilinx composite device.
- Important symbols: `struct xvip_composite_device` holding `v4l2_dev`, `media_dev`, physical `dev`, async notifier, DMA list, and aggregated `v4l2_caps`.
- Integration/risk/study notes: this is the ownership root shared across graph parsing and DMA node creation; most lifecycle flows in `xilinx-vipp.c` and `xilinx-dma.c` hang off this struct.
