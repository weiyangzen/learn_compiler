# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/vxlan_fdb_veto_ipv6.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/vxlan_fdb_veto_ipv6.sh`
- Purpose: IPv6 wrapper for `vxlan_fdb_veto.sh`.
- Important symbols/config: overrides `LOCAL_IP`, `REMOTE_IP_1/2`, checksum flags (`udp6zerocsumrx udp6zerocsumtx`), and multicast group `FF02::2`, then sources the base script.
- Integration role: reuses identical test logic while changing only address-family-sensitive inputs.
- Dependencies: whatever `vxlan_fdb_veto.sh` requires.
- Risks: wrapper assumes the sourced script consumes only these globals for family differences.
- Study notes: pattern used repeatedly in this directory: family-specific wrappers export shell variables before sourcing the shared implementation.
