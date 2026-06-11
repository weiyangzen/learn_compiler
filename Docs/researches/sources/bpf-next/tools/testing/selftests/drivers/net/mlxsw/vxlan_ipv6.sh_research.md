# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/vxlan_ipv6.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/vxlan_ipv6.sh`
- Purpose: IPv6 specialization of `vxlan.sh`, adding IPv6-only sanitization differences.
- Important symbols/config: `ADDR_FAMILY=ipv6`, IPv6 local addresses, `/128` prefix, IPv6 zero-checksum flags, `IP_FLAG=-6`; overrides two test functions before sourcing `vxlan.sh`.
- Integration role: reuses the large base VXLAN test matrix but substitutes IPv6-specific expectations: learning enabled should fail, and RX/TX zero-checksum requirements are checked independently.
- Dependencies: base `vxlan.sh`.
- Risks: function override ordering is crucial; if `vxlan.sh` later renamed those hooks, this wrapper would silently stop specializing behavior.
- Study notes: demonstrates shell-based polymorphism by defining family-specific function names consumed indirectly by the sourced script.
