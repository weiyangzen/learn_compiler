# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-nvm-parse.c

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-nvm-parse.c`
- Purpose: parses NVM/MEI/FW-provided regulatory and capability data into runtime `iwl_nvm_data`, builds band/channel maps and HT/VHT/HE/EHT capability tables, loads external NVM files, and converts MCC responses into cfg80211 regdomains.
- Important symbols/config: channel tables (`iwl_nvm_channels`, `_ext`, `_uhb`), SKU/regulatory enums, `iwl_init_channel_map()`, `iwl_init_vht_hw_capab()`, `iwl_init_he_hw_capab()`, `iwl_reinit_cab()`, `iwl_parse_mei_nvm_data()`, `iwl_parse_nvm_data()`, `iwl_parse_nvm_mcc_info()`, `iwl_read_external_nvm()`, `iwl_get_nvm()`, plus `iwl_nvm_get_regdom_bw_flags()` exposed for KUnit.
- Dependencies: heavy coupling to cfg80211/mac80211 structs, firmware capability TLVs/API versions, module params, CSR/PRPH IO for MAC address and OTP reads, MEI NVM handoff, and multiple firmware command/response layouts.
- Integration role: this is the bridge from hardware/firmware/NVM encoding to Linux-visible capabilities and regulatory behavior; later association, scan, and queue sizing logic depend on the channel arrays and capability bits built here.
- Risks/study notes: many branches are generation- and API-version-sensitive (`nvm_type`, `uhb_supported`, response version v2/v4, family 8000 vs legacy, FIPS, reduced-cap SKU, slow PCIe); HE/EHT capability tables are cloned from static defaults then patched in-place, so audit mutation sites carefully; channel validity under LAR intentionally differs from non-LAR, meaning “present in sband” is not equivalent to “currently usable.”
