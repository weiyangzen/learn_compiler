# Research: sources/bpf-next/arch/arm/mach-omap2/cm81xx.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm81xx.h`
TI81xx CM module and clockdomain offset macros used by the TI81xx clockdomain table. It contains only constants: module base offsets and the per-domain offsets for ALWON, ACTIVE, IVAHD, SGX, and DEFAULT blocks. Risk/study note: some symbolic names overlap the same numeric offsets, so correctness depends on pairing them with the right CM instance.
