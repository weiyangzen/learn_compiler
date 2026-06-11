# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/config.h

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/config.h`
Defines config/control payloads for DQA enablement, TX antenna configuration, calibration bitmaps, PHY configuration v1/v3, optional PHY-specific filters, and a small DC2DC flag enum. The main symbols are `iwl_calib_cfg` bits and `iwl_phy_cfg_cmd_v3`, which extends the base PHY config with `iwl_phy_specific_cfg`. Integration is in firmware init/configure flows such as those started from `ucode.c`; the main risk is choosing the wrong struct version or misinterpreting reserved/sentinel filter values.
