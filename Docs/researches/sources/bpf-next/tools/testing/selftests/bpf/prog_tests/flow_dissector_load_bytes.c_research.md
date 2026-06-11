# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/flow_dissector_load_bytes.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/flow_dissector_load_bytes.c`
Purpose: verifies `bpf_skb_load_bytes` is not usable from skb-less flow-dissector context by expecting the helper call to fail at runtime and the program to return `BPF_OK`. Important content is the hand-written `struct bpf_insn prog[]` and `bpf_test_load_program(BPF_PROG_TYPE_FLOW_DISSECTOR, ...)`. Dependencies: `pkt_v4` from test helpers and `bpf_prog_test_run_opts()`. Risks/study notes: this is a minimal ABI regression around helper availability rather than parsing correctness.
