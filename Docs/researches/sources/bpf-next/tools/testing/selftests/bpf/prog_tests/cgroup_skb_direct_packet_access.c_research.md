# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_skb_direct_packet_access.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_skb_direct_packet_access.c`
Purpose: smoke test for direct packet access support when running a cgroup skb program through `bpf_prog_test_run_opts()`.

Important symbols/configuration: loads `cgroup_skb_direct_packet_access`, runs program `direct_packet_access` against a dummy `test_skb[64]`, expects return value `1`, and verifies BSS `data_end` was set.

Dependencies/integration: depends on the generated skeleton and prog-test-run support.

Risks: minimal coverage; mainly checks that direct packet access fields are populated in test-run context.

Study notes: useful as a narrow regression guard for test-run emulation, not network behavior.
