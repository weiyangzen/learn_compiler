# Research: sources/bpf-next/drivers/target/target_core_tpg.c

Source group: `group-003359-18fea4d1870a`
Grouped report: `Docs/researches/groups/group-003359-18fea4d1870a_research.md`

## `sources/bpf-next/drivers/target/target_core_tpg.c`
- Purpose: generic target portal group management: node ACL lookup/allocation, dynamic demo-mode ACL creation, session shutdown triggers, TPG registration, RTPI allocation, and LUN add/remove within a portal group.
- Important symbols/configuration:
  - ACL path: `core_tpg_get_initiator_node_acl()`, `core_tpg_check_initiator_node_acl()`, `core_tpg_add_initiator_node_acl()`, `core_tpg_del_initiator_node_acl()`.
  - Dynamic ACL/device exposure: `core_tpg_add_node_to_devs()`, `target_alloc_node_acl()`, `target_shutdown_sessions()`.
  - Portal group lifecycle: `core_tpg_register()`, `core_tpg_deregister()`, `target_tpg_enable()`, `target_tpg_disable()`, RTPI helpers using `tpg_xa`.
  - LUN lifecycle: `core_tpg_alloc_lun()`, `core_tpg_add_lun()`, `core_tpg_remove_lun()`.
- Dependencies:
  - Fabric ops on `se_tpg_tfo` drive demo-mode policy, queue depth defaults, WWN/tag lookup, TPG enable/disable, and node attribute defaults.
  - Uses xarray for RTPI allocation, RCU for `lun_se_dev`, percpu refs for LUN lifetime, and ALUA attach/detach hooks.
- Integration role: this is the main object-graph assembly layer for exposing devices through a fabric endpoint. It links `se_portal_group`, `se_node_acl`, `se_lun`, and `se_device`, and installs the virtual LUN0 during TPG registration.
- Risks:
  - Dynamic ACL semantics are subtle: extra krefs, `dynamic_stop`, and demo-mode cache policy must line up with session teardown.
  - LUN removal depends on `transport_clear_lun_ref()` and RCU/list sequencing; mistakes here would be use-after-free prone.
  - RTPI registration differs for manual versus auto assignment and is only erased when `enabled`.
- Study notes:
  - Start at `core_tpg_register()` for TPG object initialization.
  - Then follow ACL creation paths and finally `core_tpg_add_lun()`/`core_tpg_remove_lun()` for export/unexport behavior.
