# Research: sources/bpf-next/tools/perf/util/rblist.h

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/rblist.h`
- Purpose: declares `struct rblist` and its callback-based API.
- Important symbols: callback hooks `node_cmp`, `node_new`, `node_delete`; inline helpers `rblist__empty()` and `rblist__nr_entries()`.
- Dependencies/config: Linux rb-tree types and `stdbool.h`.
- Integration role: foundational header for custom typed rb-tree wrappers elsewhere in perf.
- Risks: contract assumes node structs embed `struct rb_node`; misuse is unchecked at compile time.
- Study notes: comments describe intended embedding pattern for both node and owning list wrappers.
