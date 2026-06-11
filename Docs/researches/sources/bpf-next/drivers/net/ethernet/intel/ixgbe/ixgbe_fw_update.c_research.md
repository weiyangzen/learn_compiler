# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_fw_update.c

Source group: `group-002521-f5c15a2af1e1`
Grouped report: `Docs/researches/groups/group-002521-f5c15a2af1e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_fw_update.c`
- Purpose: devlink/PLDM firmware flashing path for ixgbe E610 devices, including PLDM record matching, component validation, NVM erase/write, activation, and pending-update cancellation.
- Important symbols/configuration:
  - `struct ixgbe_fwu_priv` wraps `struct pldmfw` with adapter/extack state plus activation bookkeeping.
  - `ixgbe_fwu_ops_e610` wires PLDM callbacks: record match, package data transfer, component table transfer, flash, finalize.
  - `IXGBE_FW_ERASE_TIMEOUT` is fixed at 300 seconds for module erase progress reporting.
- Main flow:
  - `ixgbe_flash_pldm_image()` is the entrypoint. It rejects non-`ixgbe_mac_e610`, maps devlink overwrite masks to firmware preservation flags, checks unified-update capability, cancels pending updates, acquires NVM, and calls `pldmfw_flash_image()`.
  - `ixgbe_send_package_data()` duplicates PLDM package data and passes it to firmware with `ixgbe_nvm_set_pkg_data()`.
  - `ixgbe_send_component_table()` only accepts `NVM_COMP_ID_OROM`, `NVM_COMP_ID_NVM`, and `NVM_COMP_ID_NETLIST`; it builds `ixgbe_aci_cmd_nvm_comp_tbl`, sends it, and validates firmware response via `ixgbe_check_component_response()`.
  - `ixgbe_flash_component()` maps PLDM component IDs to ixgbe flash module IDs and activation flags, erases inactive bank, then writes module data in chunks.
  - `ixgbe_finalize_update()` activates written banks and updates `adapter->fw_emp_reset_disabled` based on firmware response.
- Dependencies:
  - Kernel subsystems: `pldmfw`, `devlink` flash status APIs, `netlink_ext_ack`, kernel allocators, endian helpers.
  - ixgbe internals: NVM/ACI helpers such as `ixgbe_nvm_pass_component_tbl`, `ixgbe_aci_update_nvm`, `ixgbe_aci_erase_nvm`, `ixgbe_nvm_write_activate`, `ixgbe_acquire_nvm`, `ixgbe_release_nvm`, `ixgbe_discover_dev_caps`.
- Integration role:
  - This is the driver’s firmware-update implementation layer between devlink PLDM images and device-specific ACI/NVM commands.
  - `ixgbe_get_pending_updates()` and `ixgbe_cancel_pending_update()` support overwrite/retry workflows before new flashing starts.
- Risks:
  - `ixgbe_write_one_nvm_block()` ignores `extack`; failures only surface as generic transport errors.
  - `ixgbe_send_component_table()` converts any transport failure to `-EIO`, losing lower-level error detail.
  - Recovery-mode logic is asymmetric: some operations explicitly tolerate recovery mode, but many still assume normal capability access and NVM locking.
  - Cancellation is string-driven (`"fw.mgmt"`, `"fw.undi"`, `"fw.netlist"`), so callers must match exact names.
- Study notes:
  - Preserve-vs-overwrite behavior is controlled entirely by `params->overwrite_mask`.
  - Activation is deferred until all flashed components finish; `activate_flags` accumulates both preservation policy and component bank-select bits.
  - Progress/UI integration is done through `devlink_flash_update_status_notify()` and timeout notifications, not custom logging.
