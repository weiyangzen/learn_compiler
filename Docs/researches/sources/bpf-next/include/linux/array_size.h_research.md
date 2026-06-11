# Research: sources/bpf-next/include/linux/array_size.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/array_size.h`
- Purpose: common array-size utilities.
- Important symbols: `ARRAY_SIZE(arr)` with `__must_be_array` check; `ARRAY_END(arr)` yields one-past-last pointer.
- Dependencies/integration: relies on compiler helper from `linux/compiler.h`; ubiquitous across the tree.
- Risks/study notes: `ARRAY_SIZE` intentionally rejects pointers, which is the main safety property.
