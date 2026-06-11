# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_passive_lacp.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_passive_lacp.sh`
Purpose: validate `lacp_active off` semantics in 802.3ad. It creates two two-port bonds across namespaces, counts LACPDU packets with tc, checks `ad_actor_oper_port_state_str` flags, and ensures the passive side does not transmit or mark ports active while the active side continues operating; study note: waits are intentionally long because LACP pacing/state transitions are slow.
