# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_d_path_check_types.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_d_path_check_types.c`
Another negative-type test, this time proving a pointer returned from `bpf_per_cpu_ptr()` cannot be passed to `bpf_ringbuf_submit()`. Important symbols are the ringbuf map and the `active` pointer sourced from `bpf_prog_active`. Integration-wise it checks verifier memory-kind tracking across helpers; risk/study is that the code comment says “regular memory,” meaning not an owned ringbuf reservation.
