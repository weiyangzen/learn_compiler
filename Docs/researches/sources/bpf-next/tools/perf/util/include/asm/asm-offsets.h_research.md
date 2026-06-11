# Research: sources/bpf-next/tools/perf/util/include/asm/asm-offsets.h

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/include/asm/asm-offsets.h`
- Purpose: empty stub header for tools/perf builds.
- Important symbols/configuration: none; only SPDX and `/* stub */`.
- Dependencies: none directly.
- Integration role: satisfies includes from copied kernel/userspace-shared sources that expect `asm/asm-offsets.h`.
- Risks: if imported assembly starts depending on real offset constants, this stub becomes insufficient.
- Study notes: treat as build glue, not behavior.
