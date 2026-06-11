# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tcp_ca_update.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tcp_ca_update.c`
Tests updating/replacing TCP congestion-control struct_ops objects sharing the same `.name`. `ca_update_1` and `ca_update_2` differ only in init callback counter, `ca_wrong` uses a different name, and `ca_no_link` is a non-link variant; the study point is link/update semantics for named congestion-control registrations.
