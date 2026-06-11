# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_mdb.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_mdb.c`
- Purpose and symbols: MDB and multicast offload state for bridge entries. It distinguishes IPv4/IPv6 multicast MAC entries from L2 multicast, manages reusable PGID entries for L2 fanout, updates CPU-copy behavior based on VLAN membership, and supports clear/restore/write/erase flows.
- Integration, risks, study notes: depends on switchdev MDB objects, MAC-table helpers, VLAN CPU-membership checks, and PGID resource management. Visible suspicious logic: `lan966x_mdb_restore_entries` keeps a `cpu_copy` variable outside the loop and never resets it per entry, and `lan966x_mdb_l2_add` masks `mdb_entry->ports` with `BIT(CPU_PORT)` under a comment that suggests the opposite operation.
