# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_sticky_fdb.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_sticky_fdb.sh`
Single-case test for sticky FDB handling: add a sticky static entry on `swp1`, delete it through `bridge fdb del ... sticky`, inject traffic from `h2`, and verify the MAC still resolves on `swp1`. It depends on `jq`, `bridge -j fdb show`, and Mausezahn; the sequence is intentionally terse, so the main study point is sticky-learning/roaming semantics rather than broad bridge coverage.
