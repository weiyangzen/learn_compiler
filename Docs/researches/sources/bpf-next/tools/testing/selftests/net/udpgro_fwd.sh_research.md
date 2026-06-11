# Research: sources/bpf-next/tools/testing/selftests/net/udpgro_fwd.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/udpgro_fwd.sh`
- Purpose: end-to-end GRO forwarding and fraglist tests across namespaces, including bare UDP, NAT workarounds, VXLAN overlay, checksum validation, and perf runs.
- Important symbols/config: `create_ns`, `create_vxlan_pair`, `run_test`, `run_test_csum`, `run_bench`; uses counter-based expectations on `iptables`/`ip6tables`.
- Dependencies/integration: `lib.sh`, `xdp_dummy.bpf.o`, `udpgso_bench_rx/tx`, `iperf3`, `jq`, `ethtool`, VXLAN devices, bridges.
- Risks/study notes: packet-count checks allow noise tolerance; topology mutates MTUs/offloads/bridges extensively; string-built commands like `$ipt"-save"` rely on shell concatenation and are easy to misread.
