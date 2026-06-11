# Research: sources/bpf-next/arch/arm64/include/asm/numa.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/numa.h`
- Purpose: trivial arm64 NUMA wrapper.
- Key symbols/config: only includes `topology.h` and `asm-generic/numa.h`.
- Integration/risk/study: no arm64-specific policy here; it mainly exists for include-path consistency.
