# Research: sources/bpf-next/tools/perf/util/syscalltbl.c

Source group: `group-004562-d33969fed3a3`
Grouped report: `Docs/researches/groups/group-004562-d33969fed3a3_research.md`

## `sources/bpf-next/tools/perf/util/syscalltbl.c`
- Purpose: architecture-aware syscall number/name lookup backed by generated tables.
- Important symbols/config: `find_table()`, `syscalltbl__name()`, `syscalltbl__id()`, `syscalltbl__num_idx()`, `syscalltbl__id_at_idx()`, glob iteration helpers, and included generated table `trace/beauty/generated/syscalltbl.c`.
- Dependencies: ELF machine IDs, generated syscall table data, `strglobmatch()`, `bsearch()`.
- Integration role: maps syscall IDs to human-readable names and back for trace/report formatting and glob-based filtering.
- Risks: static last-table cache is unsynchronized; behavior depends entirely on generated table completeness; MIPS-specific `% 1000` normalization is heuristic but intentional.
- Study notes: `EM_SPARCV9` is normalized to `EM_SPARC`, and tables can use `EM_NONE` as a catch-all.
