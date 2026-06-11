# Research: sources/bpf-next/drivers/iommu/riscv/iommu.h

Source group: `group-002055-1880287c6ed9`
Grouped report: `Docs/researches/groups/group-002055-1880287c6ed9_research.md`

## `sources/bpf-next/drivers/iommu/riscv/iommu.h`
- Purpose: shared internal header for the RISC-V IOMMU driver core and transports.
- Important symbols: `struct riscv_iommu_queue`, `struct riscv_iommu_device`, prototypes for `riscv_iommu_init/remove/disable`, and relaxed MMIO accessor/polling macros.
- Dependencies: Linux IOMMU/types/iopoll plus `iommu-bits.h`.
- Integration role: defines the in-memory state that transport drivers populate before passing control to `iommu.c`; queue fields mirror the producer/consumer model implemented there.
- Risks: `struct riscv_iommu_queue` contains both `irq` and `qid`, but the core mostly uses `iommu->irqs[]` plus `qid`; relaxed accessors mean ordering must come from explicit barriers in the `.c` file.
- Study notes: only command and fault queues are embedded in `struct riscv_iommu_device`; page-request queue support is visible in the spec header but not yet modeled here.
