# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_map_lock.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_map_lock.c`
Spin-lock selftest using both hash-map and array-map values that embed `struct bpf_spin_lock`. `bpf_map_lock_test()` populates 16-element arrays under lock with the same random number. It validates helper availability and verifier rules for locked map value access.
