# Research: sources/bpf-next/drivers/infiniband/hw/mlx4/sysfs.c

Source group: `group-001997-eb755accd2fe`
Grouped report: `Docs/researches/groups/group-001997-eb755accd2fe_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx4/sysfs.c`
Purpose: sysfs surface for mlx4 IB SR-IOV/virtualization state: admin alias GUIDs, operational GIDs, pkeys, multicast group entries, and per-slave virtual pkey/GID mapping controls.

- Important symbols: `mlx4_ib_device_register_sysfs()`, `mlx4_ib_device_unregister_sysfs()`, `add_port_entries()`, `register_pkey_tree()`, `add_port()`, GUID handlers `show_admin_alias_guid()/store_admin_alias_guid()`, pkey remap handlers `show_port_pkey()/store_port_pkey()`.
- Configuration/details: only master functions expose most of this tree; VF SMI sysfs entries are suppressed on Ethernet ports and for master; directory layout is `iov/ports/<port>/{admin_guids,gids,pkeys,mcgs}` plus per-slave pkey trees.
- Dependencies: kobject/sysfs APIs, mlx4 SR-IOV helpers (`mlx4_get/set_admin_guid`, `mlx4_vf_*`, `mlx4_sync_pkey_table`, `mlx4_gen_pkey_eqe`), IB query helpers for gid/pkey/port.
- Integration role: management/control-plane glue, not datapath. It lets administrators inspect and override virtualization-related addressing and partitioning state that the driver/hardware consume elsewhere.
- Risks: manual kobject lifetime handling is complex and visibly repetitive; multiple error paths use repeated `kobject_put()` calls, so refcount correctness is a key review point; input parsing uses `sscanf` and accepts raw numeric strings with minimal validation.
- Study notes: separate the two trees mentally: alias-guid tree under physical ports, and pkey/gid remap tree per slave VF/PF. The latter is tightly tied to SR-IOV policy propagation.
