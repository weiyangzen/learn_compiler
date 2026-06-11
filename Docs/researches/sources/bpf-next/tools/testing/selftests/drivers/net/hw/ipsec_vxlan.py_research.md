# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/ipsec_vxlan.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/ipsec_vxlan.py`
Purpose: traffic selftest for VXLAN over transport-mode ESP with crypto offload, asserting zero TX drops and minimum throughput across all outer/inner IPv4/IPv6 combinations. Key pieces are `setup_vxlan_ipsec()` which builds mirrored VXLAN devices and xfrm state/policy on local and remote sides, `check_esp_hw_offload()`, and the `Iperf3Runner` bandwidth check inside `test_vxlan_ipsec_crypto_offload()`. Dependencies are `ip`, shell-based `ip xfrm`, `ethtool -k`, `NetDrvEpEnv`, and `iperf3`; integration role is validating driver offload behavior against both functional reachability and qstats. Risks/study notes: state/policy setup is verbose and order-dependent, remote side intentionally uses software crypto, and the test assumes userspace `iproute2` understands xfrm offload keywords.
