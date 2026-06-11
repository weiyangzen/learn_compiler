# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_redirect.c

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_redirect.c`
- Purpose: end-to-end namespace networking testbed for TC BPF redirects using neighbor redirect, `bpf_fib_lookup`, peer redirect across namespaces, L3 tunnel forwarding, and delivery-time/timestamp propagation.
- Important symbols/config: three namespaces `ns_src/ns_fwd/ns_dst`; IP/MAC constants define topology; `netns_setup_links_and_routes()` builds either veth or netkit forwarding path; `qdisc_clsact_create()` and `xgress_filter_add()` attach programs; `test_connectivity()` runs TCP and ping across IPv4/IPv6.
- Dependencies: heavy use of `network_helpers.h`, `netlink_helpers.h`, namespace helpers, multiple skeletons (`test_tc_neigh_fib`, `test_tc_neigh`, `test_tc_peer`, `test_tc_dtime`), `ip`, `ping`, TUN ioctls, pthreads.
- Integration role: this is the integration test for actual redirected traffic, not just attach metadata. It validates multi-interface TC deployment, namespace switching, tunnel cases, and timestamp/delivery-time visibility through redirected paths.
- Risks: highest environment complexity in this set: namespaces, qdiscs, TUN devices, sysctls, forwarding state, sleeps, pthread isolation, and kernel timestamp behavior. Failures can stem from infrastructure, not only BPF logic.
- Study notes: the file is split cleanly between topology setup, generic TC attach helpers, and scenario-specific tests. The `test_tc_dtime` path is the main ABI-oriented part, checking timestamp propagation across host/fwd ingress/egress priorities.
