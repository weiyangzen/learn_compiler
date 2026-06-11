# Research: sources/bpf-next/tools/testing/selftests/net/srv6_end_dt6_l3vpn_test.sh

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/srv6_end_dt6_l3vpn_test.sh`
- Purpose: IPv6-only SRv6 `End.DT6` L3VPN selftest with per-tenant VRFs and isolation checks.
- Important symbols/configuration: mirrors DT4/DT46 structure but uses only IPv6 host prefixes, NDP proxying, and `seg6local action End.DT6`.
- Dependencies/integration: depends on `lib.sh`, root, `ip`, `ping`, `vrf`, IPv6 forwarding, and SRv6 support.
- Risks/study notes: useful as the minimal DT6-specific reference because it removes IPv4 interactions; like sibling scripts, correctness depends on exact localsid rules and per-VRF route programming.
