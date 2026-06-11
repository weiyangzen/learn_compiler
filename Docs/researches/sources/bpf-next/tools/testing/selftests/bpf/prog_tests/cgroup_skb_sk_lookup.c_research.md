# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_skb_sk_lookup.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_skb_sk_lookup.c`
Purpose: tests cgroup-based socket lookup gating for connection attempts.

Important symbols/configuration: `run_lookup_test()` starts an IPv6 TCP server, stores its port into BSS, then verifies a socket created outside the test cgroup times out while a socket created inside the cgroup connects successfully. `run_cgroup_bpf_test()` attaches `ingress_lookup` to the joined cgroup.

Dependencies/integration: uses `cgroup_skb_sk_lookup_kern.skel.h`, network helpers, and cgroup helpers. The outside socket is intentionally created before joining the cgroup.

Risks: assumes cgroup ID on an existing socket is immutable across process migration, which is the core test setup. Timeout behavior for the blocked connect is part of the oracle.

Study notes: the visible harness clarifies the cgroup distinction is socket-creation-time state, not current-task state.
