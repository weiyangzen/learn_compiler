# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-hr.c

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-hr.c`
- Purpose: RF capability table and firmware declarations for HR-family Wi-Fi 6 devices.
- Important symbols/configuration: API fixed at 100, many firmware prefixes, `IWL_DEVICE_HR` capability macro, RF variants `iwl_rf_hr1`, `iwl_rf_hr`, `iwl_rf_hr_80mhz`, and user-facing product-name strings (AX101/AX200/AX201/AX203).
- Dependencies/integration: pure RF config on top of `iwl-config.h`; paired with QU/SO/MA/BZ/SC-family MAC configs.
- Risks/study notes: `iwl_rf_hr1` differs only by `tx_with_siso_diversity`, which suggests a subtle but important RF-path distinction. There is a duplicated-looking pair `IWL_SC_A_HR_A_FW_PRE` and `IWL_SC_A_HR_B_FW_PRE` both assigned `"iwlwifi-sc-a0-hr-b0"`.
