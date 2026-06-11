# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_vxlan_ipv6.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_vxlan_ipv6.sh`
- Purpose: IPv6-outer VXLAN version of the decap-error and overlay multicast-SMAC tests.
- Key symbols/config: same pattern as the IPv4 file, but the payload builders emit inner IPv6 and the outer tunnel uses IPv6 UDP with zero-checksum options.
- Dependencies/integration: same devlink/tc helper model, with `protocol ipv6` flower matching.
- Risks/study notes: useful for studying how the same parser/error cases are duplicated across outer-IP families.
