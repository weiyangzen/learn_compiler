# Research: sources/bpf-next/arch/s390/include/asm/pfault.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/pfault.h`
Simple config-gated pfault wrapper: real init/fini are called only when `CONFIG_PFAULT` is enabled, else init returns `-EOPNOTSUPP`. This isolates generic callers from config conditionals. No state is defined here.
