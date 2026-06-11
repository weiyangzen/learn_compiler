# Research: sources/bpf-next/drivers/target/target_core_configfs.c

Source group: `group-003356-69b828ab843c`
Grouped report: `Docs/researches/groups/group-003356-69b828ab843c_research.md`

## `sources/bpf-next/drivers/target/target_core_configfs.c`
- Purpose: central configfs control plane for target core. It registers `/sys/kernel/config/target`, manages fabric modules and backend HBAs/devices, exposes device attributes/WWN/PR/ALUA controls, initializes default ALUA groups, and owns the persistent metadata root (`db_root`).
- Important symbols: `target_register_template()` / `target_unregister_template()` manage fabric registration; `target_core_register_fabric()` autoloads known fabrics and instantiates their configfs groups; `target_core_make_subdev()` builds per-device configfs trees and default ALUA groups; the many `*_show`/`*_store` handlers implement userspace-facing attribute semantics; `target_core_init_configfs()` boots the subsystem and creates `core`, `alua`, and `default_lu_gp`.
- Dependencies: configfs, target-core backend/fabric interfaces, ALUA (`core_alua_*`), PR support, RAMDISK backend init, XCOPY setup, and VPD / inquiry formatting helpers from target core.
- Integration role: this file is the management front door for the whole target stack. Fabric drivers such as `sbp` register ops here; storage backends are instantiated here; ALUA/PR state is configured here; metadata paths written by ALUA code are rooted here.
- Configuration surface: visible knobs include device emulation flags, queue depth, block size, unmap/thin-provisioning settings, protocol identifiers, aliases/udev path, PR APTPL metadata import, ALUA LU-group membership, ALUA target-port-group creation and state toggles, and the global `db_root`.
- Visible risks: many stores mutate live kernel objects, so correctness relies on scattered `export_count`/configured-state checks; fabric autoload is hardcoded only for `iscsi` and `loopback`; `target_dev_lba_map_store()` uses a custom text parser with several failure paths and consistency assumptions; metadata path changes are blocked once `target_devices` is nonzero, reflecting how broadly `db_root` is shared.
- Study notes: a useful map is `fabric registration -> HBA group -> device group -> default subgroups (action/attrib/pr/wwn/alua/statistics)`. For ALUA specifically, pair this file with `target_core_alua.c`: configfs writes here ultimately call the ALUA transition and membership helpers there.
