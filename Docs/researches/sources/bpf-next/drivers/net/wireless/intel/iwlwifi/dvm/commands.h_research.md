# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/commands.h

Source group: `group-002801-859f9dc788a3`
Grouped report: `Docs/researches/groups/group-002801-859f9dc788a3_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/commands.h`
- Purpose: canonical DVM uCode API definition header; it defines firmware command IDs, notification IDs, bitfields, packed wire structs, calibration tables, and command/response payload layouts.
- Important symbols/configuration: major command namespaces include RXON (`REPLY_RXON`, `struct iwl_rxon_cmd`), station management (`REPLY_ADD_STA`, `struct iwl_addsta_cmd`), TX/RX (`struct iwl_tx_cmd`, `struct iwlagn_tx_resp`, `TX_STATUS_*`, `RATE_MCS_*`), scan (`struct iwl_scan_cmd`), power (`struct iwl_powertable_cmd`), statistics (`struct iwl_notif_statistics`, `struct statistics_*`), sensitivity/calibration (`struct iwl_sensitivity_cmd`, `struct iwl_enhance_sensitivity_cmd`, `struct iwl_calib_*`), BT coexistence, WoWLAN, and WiPAN. This subset’s calibration logic depends especially on `statistics_rx_*`, `HD_*` sensitivity table indexes, `INTERFERENCE_DATA_AVAILABLE`, and the calibration command structs.
- Dependencies: kernel types/endian helpers from `linux/ieee80211.h` and `linux/types.h`; intended to be consumed by driver implementation headers like `dev.h` and modules like `calib.c`/`debugfs.c`.
- Integration role: ABI boundary between host driver and Intel firmware. Every command send, RX notification decode, debugfs stat print, and calibration update in the visible code uses layouts or constants from here.
- Risks: packed wire structs and endian-annotated fields are easy to misuse; duplicated opcode value `0x98` is context-dependent (`REPLY_TX_POWER_DBM_CMD_V1` and `TX_ANT_CONFIGURATION_CMD`), so call sites must know the firmware generation/API path; the file is large and heterogeneous, making accidental cross-domain coupling likely.
- Study notes: for this work item, focus on four clusters: TX status/result codes, statistics notification layouts, sensitivity table indices/constants, and calibration command structs. Those are the direct inputs to `calib.c` and much of `debugfs.c`.
