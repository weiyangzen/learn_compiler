# Research: sources/bpf-next/tools/testing/selftests/net/srv6_end_dx4_netfilter_test.sh

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/srv6_end_dx4_netfilter_test.sh`
- Purpose: tests that SRv6 `End.DX4` decapsulation cooperates with netfilter PREROUTING hooks when `net.netfilter.nf_hooks_lwtunnel=1`.
- Important symbols/configuration: two-router/two-host topology without VRFs; `setup_rt_netfilter()` enables lwtunnel netfilter and installs raw-table `rpfilter --invert -j DROP`; `setup_vpn_config()` uses `seg6local action End.DX4 nh4 ... dev veth-t100`.
- Dependencies/integration: needs root, `ip`, `iptables`, SRv6 DX4 support, namespace support, and working IPv4 ping.
- Risks/study notes: script text and helper names still reflect copied DT4 ancestry; netfilter coverage is indirect via preserved connectivity, so failures may come from either SRv6 or rpfilter path handling.
