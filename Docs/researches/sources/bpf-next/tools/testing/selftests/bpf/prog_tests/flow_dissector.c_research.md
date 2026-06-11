# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/flow_dissector.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/flow_dissector.c`
Purpose: covers flow-dissector correctness for many packet layouts and attach modes. Core data is the large `tests[]` table of synthetic packets plus expected `struct bpf_flow_keys`; helpers like `init_prog_array()`, `run_tests_skb_less()`, and the namespace/direct-attach tests drive either `bpf_prog_test_run_opts()` or live TAP traffic. Dependencies: `bpf_flow.skel.h`, netns helpers, `/dev/net/tun`, prog-array tail calls, and kernel flow-dissector attach APIs. Risks/study notes: packet structs are layout-sensitive ABI fixtures, skb-less mode only exercises cases matching fixed `eth_get_headlen` flags, and namespace exclusivity semantics are part of the tested contract.
