# Research: sources/bpf-next/arch/nios2/include/asm/cpuinfo.h

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/include/asm/cpuinfo.h`
- Purpose/integration: declares the arch `struct cpuinfo` and setup entry point.
- Key symbols/deps: fields cover CPU implementation string, feature booleans, cache sizes, TLB geometry, and key addresses; exports global `cpuinfo` and `setup_cpuinfo()`.
- Study notes: this is the main shape of per-CPU descriptive state for Nios II.
