# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_tunnel.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_tunnel.c`
- Purpose: older broad tunnel selftest suite exercising metadata-mode tunnel devices with BPF programs across VXLAN, IPIP, XFRM, GRE, ERSPAN, GENEVE, and IP6TNL variants.
- Key symbols: many helpers to create/delete specific tunnel devices, static address constants for underlay/overlay, and `RUN_TEST(name, ...)` macro that isolates each subtest with setup/cleanup.
- Execution path: a dedicated thread runs all subtests to avoid namespace-side effects. Each subtest configures veth/tunnel devices, loads `test_tunnel_kern`, attaches set/get tunnel metadata programs to tunnel or veth TC hooks, optionally updates maps like `local_ip_map`, then validates via IPv4/IPv6 pings and some BSS reads (`xfrm_*` fields).
- Dependencies/integration: relies heavily on `ip`, `ip xfrm`, `ping`, `network_helpers.h`, and a single multi-program skeleton with protocol-specific programs.
- Risks/study notes: comments document packet flow well; the suite is operationally complex and mixes control-plane setup with dataplane validation, so failures can come from environment, protocol support, or BPF logic.
