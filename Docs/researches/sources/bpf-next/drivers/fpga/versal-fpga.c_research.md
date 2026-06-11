# Research: sources/bpf-next/drivers/fpga/versal-fpga.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fpga/versal-fpga.c`
- Purpose: Versal FPGA manager that hands a PDI image to platform firmware using a DMA-coherent buffer.
- Important symbols: `versal_fpga_ops_write()` allocates coherent memory, copies `buf`, calls `zynqmp_pm_load_pdi(PDI_SRC_DDR, dma_addr)`, then frees the buffer; `write_init` is a no-op.
- Dependencies/integration: depends on DMA API and Xilinx/ZynqMP firmware interface (`<linux/firmware/xlnx-zynqmp.h>`); probe enforces a 44-bit DMA mask before `devm_fpga_mgr_register()`.
- Risks: only buffer-based programming is supported here; no SG path, no explicit size validation, and all work is copied into a temporary DMA buffer. Failure visibility is limited to firmware return codes.
- Study notes: architecturally this is thin glue around secure firmware. Most policy and hardware interaction live below the Linux driver boundary.
