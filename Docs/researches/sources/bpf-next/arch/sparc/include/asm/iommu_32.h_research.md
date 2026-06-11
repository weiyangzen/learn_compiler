# Research: sources/bpf-next/arch/sparc/include/asm/iommu_32.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/iommu_32.h`
- Purpose: sun4m IOMMU register map, fault/status bit definitions, IOPTE format, and minimal helper state.
- Key symbols/config: `struct iommu_regs`, control/status bitfields (`IOMMU_CTRL_*`, `IOMMU_AFSR_*`, `IOMMU_SBCFG_*`, `IOMMU_MFSR_*`, `IOMMU_MID_*`), `IOPTE_*`, `struct iommu_struct`, and inline invalidation helpers.
- Dependencies/integration: used by sun4m SBUS DVMA setup and fault handling; depends on page and bitmap types.
- Risks/study notes: register layout is page-structured and hardware-specific; invalidation helpers only flush TLB/page state and rely on higher-level code to manage table updates and ordering.
