# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_mmap.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_mmap.c`
Mmap-able map selftest using one read-only array map and one mutable mmap-able array map. `test_mmap()` copies `in_val` to `out_val`, updates several indices in `data_map`, and computes derived values from looked-up contents. Its role is to validate mmap-related map flags and mixed helper/MMAP interaction.
