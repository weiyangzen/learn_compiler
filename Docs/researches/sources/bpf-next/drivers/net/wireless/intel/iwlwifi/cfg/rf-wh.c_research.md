# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-wh.c

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-wh.c`
- Purpose: supplemental RF capability definitions and branding for WH-family devices.
- Important symbols/configuration: `IWL_DEVICE_WH` macro defines non-EHT-capable Wi-Fi 7/6E-like capability shape (UHB yes, EHT not set), and `iwl_rf_wh_non_eht` is the only concrete config object here; product-name strings cover BE211/BE213/AX221 plus Killer variants.
- Dependencies/integration: depends on `iwl-config.h`; comment states the main `iwl_rf_wh`/`iwl_rf_wh_160mhz` currently alias FM configs elsewhere.
- Risks/study notes: this file exists because WH has at least one non-EHT specialization despite otherwise reusing FM-derived configs. Research should treat it as an override layer, not a full standalone RF description.
