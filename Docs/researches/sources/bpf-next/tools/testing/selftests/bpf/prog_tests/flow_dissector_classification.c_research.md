# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/flow_dissector_classification.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/flow_dissector_classification.c`
Purpose: integration test for live flow-dissector-based packet classification and drop behavior across plain IPv4/IPv6, IPIP, GRE, and port-range cases. Important symbols are `struct test_configuration`, `build_packet()`, `setup_tx()/setup_rx()`, `attach_and_configure_program()`, and setup/teardown helpers that program `tc` filters or tunnel links. Dependencies: `bpf_flow.skel.h`, raw/UDP sockets, `tc`, `ip`, loopback setup, and prog-array configuration. Risks/study notes: this is environment-heavy and timing-sensitive, relies on shell helpers/macros succeeding, and encap packet construction is deliberately inside-out to keep checksums valid.
