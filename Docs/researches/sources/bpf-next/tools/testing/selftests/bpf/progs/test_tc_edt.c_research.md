# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_edt.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_edt.c`
- Purpose/integration: TC pacing/EDT test that throttles one TCP flow by updating `skb->tstamp` and a hash-map timestamp.
- Key symbols/deps/risks: `flow_map`, `target_rate`, `throttle_flow()`, `TIME_HORIZON_NS`, and `ECN_HORIZON_NS`. The logic drops packets when pacing would exceed horizon and sets CE marks when delay is large; all behavior hinges on a user-space-set `target_rate`, so zero or tiny values would be problematic.
