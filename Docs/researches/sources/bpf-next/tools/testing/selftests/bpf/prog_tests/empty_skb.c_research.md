# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/empty_skb.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/empty_skb.c`
- Purpose: regression tests for handling empty or near-empty SKBs in redirect and adjust-room paths. It creates a netns with `veth` and `ipip`, loads one skeleton, and runs every program in the object against a matrix of `data_size_in`, ether types, interface targets, and expected errors/returns.
- Dependencies/integration: uses `empty_skb.skel.h`, netns setup via `ip`, `if_nametoindex()`, and `bpf_prog_test_run_opts()`. Risks/study notes: expectations differ between LWT and TC programs, with TC allowed to “succeed” for some short frames; the loop depends on program names/sections to classify semantics.
