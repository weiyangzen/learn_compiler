# Research: sources/bpf-next/tools/perf/util/annotate-data.c

Source group: `group-004545-37a39ea70416`
Grouped report: `Docs/researches/groups/group-004545-37a39ea70416_research.md`

## `sources/bpf-next/tools/perf/util/annotate-data.c`
- Purpose/integration: Core typed-memory annotation engine; resolves a memory access `(ip, reg/addr, offset)` to a DWARF type, caches discovered types/global vars, tracks register/stack state through instructions, and builds per-type sample histograms.
- Important symbols/deps: key flows are `find_data_type()` -> `find_data_type_die()` -> direct DWARF lookup or `find_data_type_block()` instruction tracking; `type_state`, stack/global-var caches, `annotated_data_type` RB trees, and member expansion (`add_member_types()`) are central; depends on libdw-facing helpers from `debuginfo.h`, disassembly context from `annotate.h`, symbol/map/thread APIs, and `symbol_conf`.
- Risks/study notes: several performance-heavy paths are visible, especially lazy full-CU global-var collection and block traversal; type dedup keys only on `(type_name,size)`, so distinct same-named types across CUs can coalesce; instruction tracking currently only activates for x86/powerpc and contains multiple bailout paths for ambiguous states.
