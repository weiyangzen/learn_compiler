# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lru_bug.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lru_bug.c`
- Purpose: regression test for a preallocated LRU map bug where `prealloc_lru_pop` could incorrectly call `check_and_init_map_value`.
- Important symbols/config: single attach/load path, tiny `usleep(1)` trigger window, final assertion on `skel->data->result`.
- Dependencies/integration: uses `lru_bug.skel.h` and whatever attached program fires asynchronously after attach.
- Risks/study notes: terse regression test with very little host scaffolding; meaning is entirely encoded in the asserted data flag and the comment.
