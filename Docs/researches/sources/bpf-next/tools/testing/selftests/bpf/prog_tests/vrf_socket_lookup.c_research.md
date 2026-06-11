# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/vrf_socket_lookup.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/vrf_socket_lookup.c`
- Purpose: namespace/VRF topology test intended to prove TC/XDP socket lookup helpers are VRF-aware.
- Important symbols/config: `setup()` creates two namespaces, two veth pairs, and a VRF in `NS0`; `attach_progs()` installs TC ingress and XDP programs from `vrf_socket_lookup.skel`; `_test_vrf_socket_lookup()` opens bound servers inside/outside VRF and checks `skel->bss->lookup_status`.
- Dependencies/integration: heavily uses `network_helpers.h` for namespace switching, servers, timeouts, and sockaddr setup; BPF side exposes `tc_socket_lookup` and `xdp_socket_lookup`.
- Risks/study notes: visible subtest calls look suspicious: every invocation passes `SOCK_STREAM, false, false`, even for UDP and `tcp_skc` variants, so this C harness appears to miss intended protocol/mode variation unless the snippet is outdated or the skeleton ignores those fields.
