# Research: sources/bpf-next/arch/mips/fw/arc/env.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/fw/arc/env.c`
Purpose: thin wrapper for ARC environment-variable lookup. Key symbol: `ArcGetEnvironmentVariable()`. Dependencies/integration: forwards to `ARC_CALL1(get_evar, name)` and is part of the ARCS PROM ABI layer. Study note: return type stays firmware-native (`PCHAR`).
