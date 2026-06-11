# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_xdp_veth.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_xdp_veth.c`
- Purpose: namespace/veth-based XDP integration tests for redirect chains, broadcast redirect via devmap groups, and devmap-egress program rewriting of source MACs.
- Key symbols: `struct net_configuration`/`veth_configuration` define a 3-veth topology; `attach_programs_to_veth_pair()` attaches local and remote programs; three scenario drivers are `xdp_veth_redirect()`, `xdp_veth_broadcast_redirect()`, and `xdp_veth_egress()`.
- Execution path: `create_network()` makes unique namespaces and veths, then each scenario loads the required skeleton objects, populates maps (`tx_port`, `map_all`, `redirect_flags`, `mac_map`, `map_egress`), attaches XDP programs in root and peer namespaces, generates traffic with `ping`, and inspects result maps/counters.
- Dependencies/integration: uses three skeleton families (`xdp_dummy`, `xdp_redirect_map`, `xdp_redirect_multi_kern`, `xdp_tx`), XDP attach APIs with varying modes, devmap/devmap-prog behavior, and `network_helpers.h` namespace helpers.
- Risks/study notes: coverage spans both attach-mode variants (`DRV_MODE`, `SKB_MODE`) and redirect flags (`BPF_F_BROADCAST`, `BPF_F_EXCLUDE_INGRESS`); cleanup is namespace-based, which keeps interface teardown simple but makes tests dependent on namespace operations succeeding.
