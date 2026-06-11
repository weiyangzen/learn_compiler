# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_forgotten_cb.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_forgotten_cb.c`
Intentionally incomplete struct_ops object: `test_1_forgotten` exists in a `struct_ops/test_1` section, but `.struct_ops.link` map `ops` leaves the callback unset. The file checks that loader/kernel behavior around unreferenced callbacks is handled explicitly; the study note is the separation between program declaration and map linkage.
