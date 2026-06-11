# Research: sources/bpf-next/drivers/iommu/generic_pt/fmt/iommu_riscv64.c

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/fmt/iommu_riscv64.c`
Purpose: concrete generic-PT instantiation for RISC-V 64-bit page tables. Important configuration is `PT_FMT riscv`, `PT_FMT_VARIANT 64`, and supported features `SIGN_EXTEND`, `FLUSH_RANGE`, and `RISCV_SVNAPOT_64K`. Integration role: emits the RISC-V-specific `pt_iommu_*` module from the shared template. Study note: feature exposure here determines what the generic core will accept at runtime.
