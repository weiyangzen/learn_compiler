# Research: sources/bpf-next/tools/testing/selftests/bpf/liburandom_read.map

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/liburandom_read.map`
GNU linker version script controlling exported symbols for `liburandom_read`. Version `LIBURANDOM_READ_1.0.0` exports four specific APIs plus `urandlib_api`; `LIBURANDOM_READ_2.0.0` re-exports only `urandlib_api` while inheriting the older version. Integration role is ABI management for shared-library symbol versioning. Risk is silent ABI drift if implementation symbols stop matching these version blocks.
