# Research: sources/bpf-next/drivers/net/dsa/qca/qca8k-common.c

Source group: `group-002374-c6a3426d862a`
Grouped report: `Docs/researches/groups/group-002374-c6a3426d862a_research.md`

## `sources/bpf-next/drivers/net/dsa/qca/qca8k-common.c`
Purpose: shared operational logic for QCA8K family switching features: register wrappers, MIB description, FDB/VTU management, bridge/STP behavior, VLANs, mirroring, LAG, MTU, EEE, and switch ID validation.

- Important symbols: `ar8327_mib`, `qca8k_fdb_*`, `qca8k_vlan_*`, `qca8k_mib_init`, `qca8k_port_set_status`, `qca8k_port_stp_state_set`, `qca8k_update_port_member`, `qca8k_port_mirror_add/del`, `qca8k_lag_*`, `qca8k_read_switch_id`.
- Dependencies: `qca8k.h`, DSA core, bridge flags, regmap.
- Integration role: exported helpers back the DSA ops table assembled in `qca8k-8xxx.c`.
- FDB logic: accesses the ATU through bulk regmap reads/writes, with `reg_mutex` serializing multi-step transactions. MDB operations reuse FDB entries by adjusting port masks.
- VLAN logic: VTU read/modify/write path supports per-port tagged/untagged membership and PVID programming. VLAN 0 is intentionally treated specially in `qca8k_vlan_add`.
- Port state/bridge logic: lookup state and learning are managed separately; bridge isolation rewrites per-port membership masks while preserving CPU-port reachability.
- Stats: if management Ethernet autocast works, `qca8k_get_ethtool_stats` uses it; otherwise it falls back to direct register reads.
- LAG: only hash TX mode and L2/L2+L3 hashes are accepted, max four member ports, and hash mode is global across all offloaded LAGs.
- Risks: `qca8k_port_mirror_del()` unconditionally logs an error at label `err`, even on success path, because the function falls through to `err:` without a success return. `qca8k_fdb_access()` returns `-1` for table-full on load instead of a standard errno. Multi-step table ops rely on callers consistently holding `reg_mutex`.
- Study notes: this file is the behavioral core of the QCA8K switch family. The mirror-delete logging bug is the most obvious visible code defect in this subset.
