# Research: sources/bpf-next/arch/alpha/kernel/core_polaris.c

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/kernel/core_polaris.c`
- Purpose: provides a compact POLARIS implementation: config-space reads/writes through dense config space, single-hose init, direct-map parameters, and simple machine-check clearing.
- Dependencies/integration/risk/study notes: depends on `asm/core_polaris.h` and generic Alpha PCI/controller infrastructure. Study note: compared with CIA/Titan/Marvel, POLARIS has very little local complexity and appears to trust firmware for more setup.
