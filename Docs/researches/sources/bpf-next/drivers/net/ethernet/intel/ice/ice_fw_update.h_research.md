# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_fw_update.h

Source group: `group-002500-f03b743402d2`
Grouped report: `Docs/researches/groups/group-002500-f03b743402d2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_fw_update.h`
- Purpose: public declarations for the firmware update entry points used elsewhere in the driver.
- Important symbols: `ice_devlink_flash_update()`, `ice_get_pending_updates()`, `ice_write_one_nvm_block()`.
- Dependencies: relies on `struct devlink`, `struct devlink_flash_update_params`, `struct netlink_ext_ack`, and the ICE PF type from other headers.
- Integration role: thin interface layer exposing the devlink flash handler, pending-update query, and a reusable single-block flash write primitive.
- Risks/study notes: no local types or guards beyond the include guard; behavior is entirely defined in `ice_fw_update.c`.
