# Research: sources/bpf-next/arch/sparc/include/asm/iommu.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/iommu.h`
- Purpose: dispatch header choosing `iommu_32.h` or `iommu_64.h`.
- Key symbols/config: no local ABI besides the width-selection preprocessor logic.
- Dependencies/integration: common include point for DMA/IOMMU code.
- Risks/study notes: all semantics live in the width-specific headers.
