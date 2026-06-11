# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_skb_pkt_end.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_skb_pkt_end.c`
- Purpose: validates an skb-oriented BPF program that depends on proper packet-end handling under checksum-complete test-run mode.
- Key symbols: `sanity_run()` feeds `pkt_v4` with `BPF_F_TEST_SKB_CHECKSUM_COMPLETE` and expects `retval == 123`; main program is `main_prog`.
- Execution path: opens/loads/attaches `skb_pkt_end`, then invokes `main_prog` via `bpf_prog_test_run_opts()`.
- Dependencies/integration: uses `network_helpers.h` packet fixture and libbpf skeleton attach/test-run APIs.
- Risks/study notes: minimalist harness; all substantive semantics are in the unseen BPF program, while user space only verifies the expected return code.
