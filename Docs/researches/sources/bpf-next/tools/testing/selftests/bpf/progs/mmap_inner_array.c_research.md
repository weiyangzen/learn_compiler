# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/mmap_inner_array.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/mmap_inner_array.c`
Purpose: tests lookup and write through an `MMAPABLE` inner array reached via a hash-of-maps. For a matching PID and only once, it looks up the inner map by PID key, writes `match_value` at key `0`, and records progress in `pid_match`, `outer_map_match`, and `done`. Study note: external setup must populate the outer hash entry.
