# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_fw_update.h

Source group: `group-002521-f5c15a2af1e1`
Grouped report: `Docs/researches/groups/group-002521-f5c15a2af1e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_fw_update.h`
- Purpose: minimal public interface for ixgbe firmware update support.
- Important symbols/configuration:
  - Declares `ixgbe_flash_pldm_image()` as the devlink flash entrypoint.
  - Declares `ixgbe_get_pending_updates()` for querying firmware-bank activation state.
- Dependencies: depends on visible types `struct devlink`, `struct devlink_flash_update_params`, `struct netlink_ext_ack`, and `struct ixgbe_adapter`, which must come from surrounding ixgbe/kernel headers.
- Integration role: isolates firmware-update call sites from implementation details in `ixgbe_fw_update.c`.
- Risks/study notes:
  - Header is intentionally thin; any future API expansion will likely happen here.
  - There are no feature guards in this header, so build-time exclusion must happen elsewhere.
