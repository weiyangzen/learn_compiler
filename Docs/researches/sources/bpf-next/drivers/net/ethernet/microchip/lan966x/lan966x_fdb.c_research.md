# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_fdb.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_fdb.c`
- Purpose and symbols: software shadow and asynchronous handling for switchdev FDB notifications across front ports, bridge masters, and LAG masters. It maintains refcounted `(MAC, VID)` entries, programs CPU-copy state via `lan966x_mac_*`, and uses an ordered workqueue to serialize deferred updates.
- Integration, risks, study notes: bridges the generic switchdev notifier model to LAN966x MAC-table helpers and VLAN CPU-membership logic. Visible risk: `lan966x->fdb_entries` has no explicit lock in this file; notifier updates are ordered, but direct readers/writers like `lan966x_fdb_write_entries` and `erase_entries` rely on higher-level serialization not shown here.
