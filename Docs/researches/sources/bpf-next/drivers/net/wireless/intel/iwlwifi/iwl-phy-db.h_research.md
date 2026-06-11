# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-phy-db.h

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-phy-db.h`
- Purpose: minimal public API for PHY DB lifecycle, section ingestion, and replay.
- Important symbols: `iwl_phy_db_init()`, `iwl_phy_db_free()`, `iwl_phy_db_set_section()`, `iwl_send_phy_db_data()`.
- Dependencies: transport and opmode headers for types.
- Integration role: keeps PHY DB opaque outside its implementation; callers only manage handle and data flow.
- Risks/study notes: the ABI is intentionally narrow, so understanding actual section semantics requires the `.c` file and firmware packet definitions.
