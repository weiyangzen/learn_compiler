# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/rfi.h

Source group: `group-002805-13f50682cd15`
Grouped report: `Docs/researches/groups/group-002805-13f50682cd15_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/rfi.h`
Defines firmware ABI for RF interference mitigation lookup tables.

- Purpose: models an OEM/default frequency-to-channel interference table sent to firmware and a smaller installed-table response/disable notification.
- Important symbols: `iwl_rfi_lut_entry`, `iwl_rfi_config_cmd`, `iwl_rfi_freq_table_status`, `iwl_rfi_freq_table_resp_cmd`, `iwl_rfi_deactivate_notif`.
- Dependencies: only fixed-width types; no external header coupling in this file.
- Integration role: driver can upload a 24-entry LUT, while firmware can report the 4 active installed entries and whether DVFS/feature state blocks use.
- Risks/study notes: table dimensions are fixed and small; status handling matters because `DVFS_NOT_READY` implies retry rather than permanent failure. The deactivate notification carries only a numeric reason, so semantic decoding must live elsewhere.
