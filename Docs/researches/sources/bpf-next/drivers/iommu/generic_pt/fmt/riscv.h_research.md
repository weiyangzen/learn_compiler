# Research: sources/bpf-next/drivers/iommu/generic_pt/fmt/riscv.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/fmt/riscv.h`
Purpose: RISC-V format implementation, covering Sv39/Sv48/Sv57 behavior plus Svnapot 64K contiguous mappings. Important symbols: `RISCVPT_*` PTE bits, `riscvpt_load_entry_raw()`, `riscvpt_install_leaf_entry()`, `riscvpt_iommu_set_prot()`, and `riscvpt_iommu_fmt_hw_info()`. Dependencies are generic PT core helpers, IOMMU prot flags, and format-specific `defs_riscv.h`; integration role is defining the full `pt_*` interface for RISC-V instantiations. Risks/study notes: NAPOT support is restricted to level 0 and 64K, and the code treats leaf-vs-table based on R/W/X bits rather than a dedicated present/table distinction.
