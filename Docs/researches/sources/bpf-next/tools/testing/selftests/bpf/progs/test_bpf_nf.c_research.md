# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_bpf_nf.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_bpf_nf.c`
Comprehensive conntrack/nat helper selftest for both XDP and TC. `nf_ct_test()` and `nf_ct_opts_new_test()` exercise invalid opts, lookup/alloc/insert/release flow, timeout/status mutation, NAT info, mark propagation, ct zones/directions, and error-code capture through globals; the main risks are struct layout assumptions for opts and correctness of helper-specific state transitions.
