# Research: sources/bpf-next/tools/testing/selftests/net/double_udp_encap.sh

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/double_udp_encap.sh`
- Purpose: end-to-end regression suite for double UDP encapsulation over VXLAN/Geneve, covering segmentation, aggregation, GRO hints, checksum modes, and inner-protocol inheritance.
- Important symbols: `create_gnv_endpoint()` uses the YNL Python CLI to create Geneve devices; `create_vxlan_endpoint()` builds VXLAN devices through `ip link`; `create_ns*()` assemble nested tunnels; `run_test()` uses `udpgso_bench_tx/rx`, iptables counters, and a compiled BPF filter to count wire packets versus logical payload packets.
- Dependencies/integration: depends on `lib.sh`, `pyynl` CLI, `udpgso_bench_tx`, `udpgso_bench_rx`, `nfbpf_compile`, `jq`, `ethtool`, iptables/ip6tables, and namespace support. It is tightly coupled to kernel tunnel offload/GSO/GRO behavior.
- Risks/study notes: the BPF filter uses fixed header offsets, so it is brittle by design; offload toggles and GRO behavior are environment-sensitive; several scenarios exist specifically to verify when GRO should not coalesce.
