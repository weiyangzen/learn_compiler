# Research: sources/bpf-next/drivers/dma/xilinx/Makefile

Source group: `group-001275-afb38b3ceb91`
Grouped report: `Docs/researches/groups/group-001275-afb38b3ceb91_research.md`

## `sources/bpf-next/drivers/dma/xilinx/Makefile`
Kbuild fragment selecting Xilinx DMA driver objects.

- Purpose: compiles Xilinx DMA drivers conditionally by Kconfig symbol.
- Important symbols/configuration: `CONFIG_XILINX_DMA` builds `xilinx_dma.o`; `CONFIG_XILINX_XDMA` builds `xdma.o`; ZynqMP variants map to `zynqmp_dma.o` and `xilinx_dpdma.o`.
- Integration role: this file is the build-system entry for the Xilinx subdirectory; `xdma.c` and `xdma-regs.h` belong to the `CONFIG_XILINX_XDMA` path.
- Risks: none in logic terms, but feature visibility depends entirely on Kconfig selection.
- Study notes: useful mainly for confirming compilation unit names and feature boundaries.
