# Research: sources/bpf-next/drivers/target/target_core_fabric_configfs.c

Source group: `group-003357-65d2172a94d0`
Grouped report: `Docs/researches/groups/group-003357-65d2172a94d0_research.md`

## `sources/bpf-next/drivers/target/target_core_fabric_configfs.c`
- Purpose: generic configfs scaffolding for target fabrics. It builds the WWN/TPG/LUN/NP/ACL/mapped-LUN tree and wires configfs link/unlink/release callbacks into target-core operations.
- Important symbols: `TF_CIT_SETUP*` macros populate `config_item_type` objects in `struct target_fabric_configfs`; `target_fabric_mappedlun_link()` and `target_fabric_port_link()` are the key symlink handlers; `target_fabric_make_*()` functions create mapped LUNs, node ACLs, network portals, LUNs, TPGs, and WWNs; `target_fabric_tpg_base_enable_*` and `_rtpi_*` expose TPG enablement and RTPI control.
- Dependencies/configuration: depends on fabric-driver callbacks in `tf->tf_ops` (`fabric_make_*`, `fabric_drop_*`, `fabric_post_link`, `fabric_enable_tpg`, attr tables), plus core helpers such as `core_dev_add_lun()`, `core_dev_add_initiator_node_lun_acl()`, `core_tpg_add_initiator_node_acl()`, and ALUA/stat setup helpers.
- Integration role: this is the control-plane entrypoint. User-created configfs objects eventually call into `target_core_device.c` and TPG helpers to create runtime LUN mappings and backend attachments.
- Risks: configfs lifetimes are multi-stage and easy to misread. Many drop paths only remove default groups and rely on later `.release` callbacks for the actual free. Link validation is strict: mapped-LUN symlinks must stay within the same WWN/TPG. `target_fabric_port_link()` rejects partially configured devices using `target_dev_configured()`.
- Study notes: mapped-LUN write-protect defaults come either from an existing dynamic ACL mapping or the fabric’s production-mode write-protect check; TPG `rtpi` cannot be changed while enabled; the “statistics” and “fabric_statistics” groups are placeholders whose default subgroups are populated by target-core or fabric-specific code.
