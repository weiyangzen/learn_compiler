# Research: sources/bpf-next/net/tipc/name_table.h

Source group: `group-004150-267311224e23`
Grouped report: `Docs/researches/groups/group-004150-267311224e23_research.md`

## `sources/bpf-next/net/tipc/name_table.h`
- Purpose: exported types/constants for publications, the global name table, and destination-list helpers.
- Important symbols/config: `TIPC_NAMETBL_SIZE` hash size, `TIPC_ANY_SCOPE`, reserved service type `TIPC_ZM_SRV`; `struct publication` carries multiple list memberships plus RCU lifetime; `struct name_table` tracks local-scope lists, cluster-scope list/lock, publication count, replicast destination count, and send sequence number.
- Dependencies/integration: shared by name-table, name-distribution, node, and socket code; prototypes expose publish/withdraw/lookup/subscription and multicast destination helper APIs.
- Risks: `publication` participates in several independent lists (`binding_node`, `binding_sock`, `local_publ`, `all_publ`, `list`), so removal order and lifetime discipline are critical.
- Study notes: `rc_dests` and `snd_nxt` are small but important state variables for distribution strategy and sequencing.
