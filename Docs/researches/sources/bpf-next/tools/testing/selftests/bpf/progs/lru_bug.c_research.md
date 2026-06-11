# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/lru_bug.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lru_bug.c`
Purpose: regression test around stale map-value pointers and `__kptr_untrusted` fields in an LRU hash. One hook deletes the only map entry and then writes a task pointer through the stale value pointer before triggering another hook that updates the same key; `result` reports whether the stale write incorrectly survived. Study note: this is specifically about post-delete memory reuse safety.
