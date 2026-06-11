# Research: sources/bpf-next/arch/powerpc/sysdev/dcr.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/dcr.c`
Provides OF helpers to parse `dcr-reg` tuples and exports the shared `dcr_ind_lock`. The visible contract is simple, but failures return `0`, which can be ambiguous with a real base/length of zero.
