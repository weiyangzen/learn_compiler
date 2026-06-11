# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_l4lb.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_l4lb.c`
A full TC L4 load balancer sample used as a selftest workload. Key symbols are the packet parser helpers, Jenkins hash functions, maps for VIPs/reals/ch rings/stats/control values, and `balancer_ingress()` calling `process_packet()`. It integrates as a realistic verifier/codegen stressor for packet parsing, hashing, map lookups, and tunnel redirect; the primary risks are pointer-bounds correctness and tight dependence on packet layout assumptions.
