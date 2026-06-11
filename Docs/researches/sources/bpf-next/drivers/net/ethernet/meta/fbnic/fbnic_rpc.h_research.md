# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_rpc.h

Source group: `group-002586-cac561405554`
Grouped report: `Docs/researches/groups/group-002586-cac561405554_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_rpc.h`
- Purpose: shared TCAM/RSS data structures, state enums, layout constants, and helper prototypes for RPC/filter programming.
- Important symbols/config: TCAM state machine (`DISABLED/VALID/ADD/DELETE`), MAC/IP/action/TCE entry counts, `struct fbnic_mac_addr`, `struct fbnic_ip_addr`, `struct fbnic_act_tcam`, RSS rule indexes, MAC owner bits, and reserved MACDA/action table regions.
- Dependencies/integration: consumed by netdev RX-mode code and RPC implementation; macros expose hardware field layouts used to pack TCAM entries.
- Risks/study notes: address ownership bits intentionally overlap action-table indices for host RSS rules, so the bitmap doubles as both ownership tracking and update targeting. Reserved indices for BMC, broadcast, host MAC, and promisc are core invariants.
