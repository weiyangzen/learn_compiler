# Research: sources/bpf-next/drivers/iommu/msm_iommu_hw-8xxx.h

Source group: `group-002054-acea5ef15cdd`
Grouped report: `Docs/researches/groups/group-002054-acea5ef15cdd_research.md`

## `sources/bpf-next/drivers/iommu/msm_iommu_hw-8xxx.h`
- Purpose: massive register/mask/shift macro layer for MSM IOMMU hardware, covering global registers, context-bank registers, TLB fields, translation descriptors, and convenience getters/setters.
- Important symbols: low-level accessors `GET_*`/`SET_*`, field helpers `GET_FIELD`/`SET_FIELD`, page-table constants (`NUM_FL_PTE`, `FL_*`, `SL_*`), and the full register map (`CR`, `TTBR0`, `FSR`, `TLBIVA`, etc.).
- Integration role: all hardware accesses in `msm_iommu.c` go through these macros, effectively making this header the hardware ABI specification for the driver.
- Dependencies: assumes MMIO `readl/writel` semantics and ARMv7-style context-bank layout with `CTX_SHIFT`. No standalone logic beyond macro expansion.
- Risks: macros evaluate arguments multiple times and perform read-modify-write sequences without local locking; callers must provide serialization. The file is easy to misuse because names differ subtly (`TLBLCKR` vs `TLBLKCR`, `PAR_NOFAULT_*` vs `FAULT_*`).
- Study notes: when tracing driver behavior, map high-level calls like `SET_CTX_TLBIALL()` or `SET_CONTEXTIDR_ASID()` back here to understand exact register offsets and bit encodings.
