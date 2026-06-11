# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_fw_update.c

Source group: `group-002500-f03b743402d2`
Grouped report: `Docs/researches/groups/group-002500-f03b743402d2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_fw_update.c`
- Purpose: devlink-driven PLDM firmware update path for ICE NIC flash components. It matches PLDM records to the device, sends package/component metadata to firmware, erases and writes inactive NVM banks, activates the new banks, and reports required reset behavior.
- Important symbols: `struct ice_fwu_priv` carries the `pldmfw` context plus PF/extack state and activation/reset bookkeeping. Core flow is `ice_devlink_flash_update()` -> `pldmfw_flash_image()` with driver callbacks in `ice_fwu_ops_e810`/`ice_fwu_ops_e822`.
- Component handling: only `NVM_COMP_ID_OROM`, `NVM_COMP_ID_NVM`, and `NVM_COMP_ID_NETLIST` are accepted. These map to devlink component names `fw.undi`, `fw.mgmt`, and `fw.netlist`, to specific flash modules, and to activation flags.
- Firmware/AdminQ dependencies: heavy use of NVM AQ helpers such as `ice_nvm_set_pkg_data`, `ice_nvm_pass_component_tbl`, `ice_aq_update_nvm`, `ice_aq_erase_nvm`, `ice_nvm_write_activate`, plus event wait helpers `ice_aq_prep_for_event`/`ice_aq_wait_for_event`. It also depends on the generic Linux `pldmfw` parser/executor.
- Integration role: this is the ICE implementation behind devlink flash update. It also exposes `ice_get_pending_updates()` and `ice_write_one_nvm_block()` for related driver flows.
- Risks: correctness depends on firmware event ordering and long waits (`15 * HZ` write completion, `300s` erase timeout). Several paths translate firmware status into generic `-EIO`, so root-cause detail is mostly in logs/extack. Component filtering for `params->component` only supports `fw.mgmt`; other single-component requests are rejected.
- Study notes: `ice_check_component_response()` is the policy gate for whether firmware allows a component update. `ice_op_pci_match_record()` is a special E822 matcher that treats zero TLV values as wildcards and also accepts `ICE_DEV_ID_E822_SI_DFLT`.
