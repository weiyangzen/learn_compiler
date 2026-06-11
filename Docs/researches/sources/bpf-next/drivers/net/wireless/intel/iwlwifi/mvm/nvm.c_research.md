# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/nvm.c

Source group: `group-002817-c7f42fad7e6a`
Grouped report: `Docs/researches/groups/group-002817-c7f42fad7e6a_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/nvm.c`

Purpose: reads NVM/OTP sections from firmware, optionally overlays an external NVM file, parses the sections into `struct iwl_nvm_data`, can write stored NVM sections back to the NIC, and handles MCC/regulatory update commands.

Important symbols/configuration:
- `IWL_NVM_DEFAULT_CHUNK_SIZE` is 2 KiB; all NVM read/write transfers are chunked.
- `iwl_nvm_write_chunk()` / `iwl_nvm_read_chunk()` send `NVM_ACCESS_CMD` with `NVM_WRITE_OPCODE`/`NVM_READ_OPCODE` and validate FW responses.
- `iwl_nvm_read_section()` loops until a short read, guards EEPROM-size overflow, and applies `iwl_nvm_fixups()`.
- `iwl_parse_nvm_sections()` enforces mandatory sections based on `trans->cfg->nvm_type` and selects section pointers for `iwl_parse_nvm_data()`.
- `iwl_nvm_init()` allocates a staging buffer, reads all sections, populates `mvm->nvm_sections[]`, fills debugfs blobs, optionally calls `iwl_read_external_nvm()`, then sets `mvm->nvm_data`.
- `iwl_mvm_update_mcc()` sends `MCC_UPDATE_CMD` and normalizes multiple response versions (`v8`, `v4`, `v3`) into an allocated `iwl_mcc_update_resp_v8`-shaped buffer.

Dependencies:
- Uses `iwl_mvm_send_cmd()`, transport config (`eeprom_size`, `nvm_hw_section_num`, `nvm_type`), firmware capability/version lookup, NVM parsing/fixup utilities, and cfg80211 regulatory helpers.
- MCC/regdomain flow depends on `iwl_mvm_is_lar_supported()`, `iwl_mvm_get_regdomain()`, `iwl_mvm_get_current_regdomain()`, `iwl_bios_get_mcc()`, and SAR profile lookup.

Integration role:
- `iwl_nvm_init()` is part of driver bring-up from `ops.c`; success populates `mvm->nvm_data`, which many capability helpers and runtime decisions depend on.
- `iwl_mvm_init_mcc()` and `iwl_mvm_rx_chub_update_mcc()` integrate NVM/LAR state with cfg80211 regulatory state and firmware MCC notifications.

Risks:
- Response-version handling is strict; wrong payload length checks or mismatched struct sizes would corrupt regulatory data handling.
- `size_read + offset + length` overflow protection matters for older EEPROM-style devices.
- The read path applies `iwl_nvm_fixups()` twice: once on the aggregated section buffer and once on the duplicated per-section buffer. That is visible behavior worth validating if fixups are not idempotent.

Study notes:
- The main control flow is `iwl_nvm_init()` -> section reads -> optional external NVM -> `iwl_parse_nvm_sections()`.
- For regulatory work, track the split between “query/set MCC in firmware” (`iwl_mvm_update_mcc`) and “install regdomain into cfg80211” (`iwl_mvm_init_mcc`, `iwl_mvm_rx_chub_update_mcc`).
