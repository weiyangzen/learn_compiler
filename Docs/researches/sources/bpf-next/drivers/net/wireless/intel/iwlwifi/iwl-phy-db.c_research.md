# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-phy-db.c

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-phy-db.c`
- Purpose: stores firmware-supplied PHY database sections, groups channel-specific calibration blobs, and re-sends them to runtime firmware via host commands.
- Important symbols: opaque `struct iwl_phy_db`, section type enum, `iwl_phy_db_init/free/set_section()`, channel-group mapping helpers (`channel_id_to_papd`, `channel_id_to_txp`), `iwl_send_phy_db_data()`.
- Dependencies: firmware RX packet layout (`iwl_calib_res_notif_phy_db`), host-command transport send path, and driver logging.
- Integration role: acts as staging cache between calibration notifications and later runtime-image initialization.
- Risks/study notes: channel-group allocation assumes firmware sends largest index first; `iwl_phy_db_set_section()` uses `GFP_ATOMIC`, so allocation failure paths matter; channel validation/table mapping is hardcoded for 2.4/5 GHz only in visible code.
