# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/coex.h

Source group: `group-002880-4694711edff0`
Grouped report: `Docs/researches/groups/group-002880-4694711edff0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/coex.h`
- Purpose: coexistence public header defining enums, thresholds, request opcodes, scoreboard bits, TDMA/table control vocabulary, small parameter structs, and exported APIs used by the rest of `rtw88`.
- Important symbols: run reasons (`enum coex_runreason`), antenna phases, BT status/profile/algorithm enums, scoreboard bits (`COEX_SCBD_*`), RSSI-state helpers, notification enums for IPS/LPS/scan/connect/media events, and small structs like `coex_table_para`, `coex_tdma_para`, `coex_rf_para`, `coex_5g_afh_map`.
- Dependencies: chip-specific coexistence hooks are abstracted through inline wrappers like `rtw_coex_set_init()`, `rtw_coex_set_ant_switch()`, `rtw_coex_set_gnt_fix()`, `rtw_coex_set_wl_tx_power()`, and `rtw_coex_set_wl_rx_gain()`, all dispatched through `rtw_chip_info->ops`.
- Integration role: this header is the stable interface for coexistence notifications and chip hooks. Other subsystems call `rtw_coex_*_notify()` entry points; chip code implements the lower-level setup callbacks.
- Risks: many enums and bit positions are protocol/register contract values, so renumbering would break behavior; the response parsing macros cast payloads to `__le64 *`, so callers must provide sufficiently aligned and sized buffers.
- Study notes: the header gives the vocabulary needed to read `coex.c`. In particular, scoreboard semantics, TDMA phase names, and reason codes explain most of the control flow there.
