# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_special_blocks.h

Source group: `group-001007-e7fbd4886a09`
Grouped report: `Docs/researches/groups/group-001007-e7fbd4886a09_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_special_blocks.h`
- Purpose: auto-generated inventory of “special blocks” for Gaudi2 as a macro-expanded initializer list.
- Important symbols: `GAUDI2_SPECIAL_BLOCKS` expands to many tuples keyed by `GAUDI2_BLOCK_TYPE_*` and base addresses. Visible block types include TPC, HMMU, MME, EU_BIST, SYNC_MNGR, HIF, RTR, SRAM, EDMA, DEC, PCIE, PSOC, PLL, PDMA, CPU, PMMU, XBAR, ROT, ARC_FARM, HBM, NIC, and XFT.
- Data pattern: each tuple contains a block type, a base MMIO address, and several numeric parameters that appear to encode replication count, sub-instance count, and stride/offset metadata.
- Integration role: consumers can build discovery tables for diagnostics, topology walking, or per-block register access without open-coding the hardware map.
- Dependencies: requires the block-type enum and the struct/tuple consumer definition from elsewhere; this file alone does not name the tuple fields.
- Risks: tuple semantics are opaque here, so misuse is easy without the companion struct definition; because this is a macro, errors surface only at the expansion site; generator accuracy is critical because the dataset spans large portions of the chip.
