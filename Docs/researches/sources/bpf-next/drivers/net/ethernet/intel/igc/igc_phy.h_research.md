# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_phy.h

Source group: `group-002517-784e8a5412df`
Grouped report: `Docs/researches/groups/group-002517-784e8a5412df_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_phy.h`

- Purpose: exported PHY helper declarations for the rest of the driver.
- Exported API groups:
  - Reset/link/power: `igc_check_reset_block`, `igc_phy_hw_reset`, `igc_phy_has_link`, `igc_setup_copper_link`, `igc_power_up_phy_copper`, `igc_power_down_phy_copper`.
  - Identification/info: `igc_get_phy_id`, `igc_check_downshift`, `igc_read_phy_fw_version`.
  - Register access: `igc_write_phy_reg_gpy`, `igc_read_phy_reg_gpy`.
- Dependencies/configuration:
  - Includes `igc_mac.h`, so consumers get the `igc_hw` type and related definitions through that dependency.
- Integration role:
  - Serves as the visible PHY control contract used by the main driver and hardware-init code.
- Risks:
  - The header exposes GPY-specific accessors without documenting the encoded offset convention; that detail must be learned from `igc_phy.c`.
- Study notes:
  - Like `igc_nvm.h`, this header is intentionally thin; the operational detail is in the implementation file.
