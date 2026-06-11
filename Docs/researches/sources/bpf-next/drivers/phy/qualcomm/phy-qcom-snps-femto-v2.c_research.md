# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-snps-femto-v2.c

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-snps-femto-v2.c`
- Purpose: Qualcomm Synopsys FEMTO USB HS PHY v2 driver with clock/reset/regulator bring-up and DT-controlled analog override programming.
- Important symbols/config: `struct override_param_map` maps DT properties to register/bitfield encodings; `sc7280_snps_7nm_phy` is the visible override table set. `struct qcom_snps_hsphy` stores bulk clocks, reset, regulators, mode, and an `update_seq_cfg[]` list of pending override writes.
- Dependencies/integration: generic PHY, bulk clocks, reset, regulators, runtime PM, and OF match data. `qcom_snps_hsphy_read_override_param_seq()` reads only the override properties described by the matched table.
- Runtime behavior: `qcom_snps_hsphy_init()` enables rails/clocks, toggles reset, sets UTMI/common overrides, applies any stored analog overrides, and exits POR/suspend states. Runtime suspend enables auto-resume only for host mode.
- Risks/study notes: `qcom_snps_hsphy_override_param_update_val()` does not validate “no exact match” cleanly; if a DT value is not present in the mapping table, the loop falls through to the last table entry. The clock init path also notes incomplete DT clock modeling and manually fetches clocks instead of using full bulk lookup.
