# Research: sources/bpf-next/tools/perf/tests/maps.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/maps.c`
- Purpose: unit tests for map overlap handling in the `maps` container.
- Key symbols: `check_maps()` iterates the resulting map tree and verifies range, DSO name, and refcount; `test__maps__merge_in()` checks fragmentation of a large kcore map around inserted BPF program maps; `test__maps__fixup_overlap_and_insert()` checks split insertion and full eclipse removal.
- Dependencies/integration: uses `maps__insert`, `maps__merge_in`, `maps__fixup_overlap_and_insert`, and `dso__new_map`.
- Risks/study notes: refcount equality to `1` is part of the assertions, so the tests verify ownership discipline as well as interval math.
