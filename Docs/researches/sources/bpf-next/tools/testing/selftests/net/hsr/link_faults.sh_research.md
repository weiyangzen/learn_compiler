# Research: sources/bpf-next/tools/testing/selftests/net/hsr/link_faults.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/hsr/link_faults.sh`
Purpose: Stress-style resilience tests for HSRv0, HSRv1, and PRP under cut links, packet loss, high loss, and reordering.

Important symbols/configuration: `ALL_TESTS` enumerates scenario/protocol combinations. `setup_hsr_topo` builds a 3-node HSR ring; `setup_prp_topo` builds a 2-node dual-link PRP topology. `wait_for_hsr_node_table` blocks until debugfs node tables contain merged entries. `check_ping` sends 400 pings at 10 ms intervals and parses duplicates/loss. Fault injection uses `tc netem` on one or both slave links, or asynchronously brings one link down during a running ping.

Dependencies: `../lib.sh`, `ip`, `tc`, HSR debugfs.

Integration role: Regression coverage for recovery/duplicate-elimination properties under degraded link conditions rather than simple connectivity.

Risks: Duplicate allowances are hardcoded (`40`) and rely on timing assumptions from `netem` delay and ping interval. The tests accept duplicates up to a threshold rather than asserting exact counts.

Study notes: The comment explains why a 50 ms base delay is chosen: it deliberately creates queueing so reordering can be observed.
