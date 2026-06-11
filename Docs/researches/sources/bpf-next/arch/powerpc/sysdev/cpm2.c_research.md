# Research: sources/bpf-next/arch/powerpc/sysdev/cpm2.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/cpm2.c`
Contains CPM2 global management: IMMR mapping/reset, serialized `cpm_command()`, baud-rate generator setup, CPM clock routing, and pin mux/configuration. Important globals are `cpmp` and `cpm2_immr`; risks are MMIO polling with fixed loop bounds, large hard-coded clock maps, and heavy dependence on board-specific register semantics.
