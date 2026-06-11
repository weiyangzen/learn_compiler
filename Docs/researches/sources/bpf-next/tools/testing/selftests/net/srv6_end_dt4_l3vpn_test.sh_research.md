# Research: sources/bpf-next/tools/testing/selftests/net/srv6_end_dt4_l3vpn_test.sh

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/srv6_end_dt4_l3vpn_test.sh`
- Purpose: IPv4-only analogue of the DT46 VPN test, focused on SRv6 `End.DT4` decapsulation into tenant VRFs.
- Important symbols/configuration: similar structure to DT46 but only builds IPv4 host addressing and `seg6local action End.DT4`; host-side routing checks only use IPv4 pings.
- Dependencies/integration: same general dependencies as DT46, minus IPv6 tenant traffic validation.
- Risks/study notes: narrower data-plane surface makes it a cleaner reference for DT4-specific behavior; route and proxy-ARP setup are central, since there is no IPv6 host traffic to cross-check the topology.
