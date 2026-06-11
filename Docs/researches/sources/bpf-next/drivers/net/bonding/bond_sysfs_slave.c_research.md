# Research: sources/bpf-next/drivers/net/bonding/bond_sysfs_slave.c

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/bonding/bond_sysfs_slave.c`
- Purpose: exports read-only per-slave sysfs files on slave kobjects.
- Important symbols: custom `struct slave_attribute`, `slave_show()`, and the `slave_attrs[]` list; concrete show methods cover state, MII status, link failure count, permanent MAC, queue ID, and limited 802.3ad state.
- Dependencies: bonding slave state helpers, `to_slave(kobj)`, RCU for aggregator access, and generic sysfs file creation/removal.
- Integration role: complements the per-bond sysfs group with per-slave inspection points; used after a device is enslaved and its slave kobject exists.
- Risks: most 802.3ad fields degrade to `"N/A"` outside 802.3ad mode or without an attached aggregator, so consumers cannot assume numeric output.
- Study notes: very small file; the main design detail is that slaves use their own lightweight attribute type and `sysfs_ops`, not ordinary `device_attribute`.
