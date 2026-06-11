# Research: sources/bpf-next/arch/alpha/kernel/core_wildfire.c

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/kernel/core_wildfire.c`
- Purpose: probes Wildfire topology (QBB/PCA/hose maps), initializes hoses and PCI DMA windows, and provides Wildfire config-space and TBI operations.
- Dependencies/integration/risk/study notes: built around large topology masks/maps and many Wildfire CSR blocks. Main risks are raw register-signature probing, many globals encoding discovered topology, and an explicit `FIXME` in machine-check handling that PCI error clearing is incomplete.
