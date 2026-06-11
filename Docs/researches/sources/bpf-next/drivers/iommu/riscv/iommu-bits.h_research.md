# Research: sources/bpf-next/drivers/iommu/riscv/iommu-bits.h

Source group: `group-002055-1880287c6ed9`
Grouped report: `Docs/researches/groups/group-002055-1880287c6ed9_research.md`

## `sources/bpf-next/drivers/iommu/riscv/iommu-bits.h`
- Purpose: authoritative register, bitfield, in-memory structure, queue format, and command-builder definitions for the RISC-V IOMMU spec.
- Important symbols: register offsets `RISCV_IOMMU_REG_*`, capability bits, DDTP/queue CSR fields, `struct riscv_iommu_dc`, `struct riscv_iommu_pc`, `struct riscv_iommu_command`, `struct riscv_iommu_fq_record`, `struct riscv_iommu_pq_record`, `struct riscv_iommu_msipte`, plus inline command constructors like `riscv_iommu_cmd_inval_vma()` and `riscv_iommu_cmd_iofence()`.
- Dependencies: Linux `bitfield.h`, `bits.h`, page macros, and 64-bit register access conventions.
- Integration role: shared ABI header for all RISC-V IOMMU code paths; `iommu.c`, `iommu-pci.c`, and `iommu-platform.c` all depend on these encodings matching hardware exactly.
- Risks: this file mixes architectural layout and software convenience helpers, so any field mismatch would corrupt queue traffic or device contexts silently; helper builders often mutate `cmd->dword0` incrementally, so caller must start from a known command initializer.
- Study notes: the header already exposes future-facing features not fully used in `iommu.c` yet, especially PASID/PDT/MSI virtualization and page-request queues.
