# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_lirc_mode2_kern.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_lirc_mode2_kern.c`
Infrared decoder sample for `lirc_mode2`. It inspects pulse samples and triggers either `bpf_rc_keydown()` or `bpf_rc_pointer_rel()` based on encoded bits in the sample duration. This integrates as remote-control helper coverage; correctness depends on the test harness feeding suitably encoded pulse values.
