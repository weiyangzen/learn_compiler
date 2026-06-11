# Research: sources/bpf-next/drivers/iommu/generic_pt/fmt/defs_riscv.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/fmt/defs_riscv.h`
Purpose: type shim for RISC-V formats, selecting 32-bit or 64-bit entry types and write-attribute structure. Important symbols are `pt_riscv_entry_t`, `pt_vaddr_t`, `pt_oaddr_t`, and `struct riscvpt_write_attrs`. Integration role: lets the same generic PT core compile against multiple RISC-V entry widths. Study note: `PT_RISCV_32BIT` changes both entry storage type and the write-attrs aliasing.
