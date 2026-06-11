# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_btc.h

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_btc.h`
Purpose: public definitions for the 8723AE Bluetooth coexistence policy layer.

Important symbols/configuration:
- Counter thresholds and levels (`BT_TXRX_CNT_THRES_*`, `BT_TXRX_CNT_LEVEL_*`).
- TDMA/PTA/RF-corner/rate-adaptation control constants.
- C2H event IDs (`enum rtl8723e_c2h_evt_v0`), BT states/spec enums, and `struct c2h_evt_hdr`.
- Declares public entry points for coexistence execution, C2H handling, media-status notification, and pre-LPS shutdown.

Dependencies: includes `btc.h` and `hal_bt_coexist.h`.

Integration role: header contract for the BT coexistence engine and its firmware event interface.

Risks:
- Reuses many numeric literals and cross-header definitions; understanding command/event flow requires reading multiple headers together.
- `BT_INFO_STATE_MAX = 7` appears lower than some preceding enum values, which is easy to misuse if treated as count/end marker.

Study notes: this header is the protocol/policy glossary for `hal_btc.c`; the C2H event enum is especially useful when tracing firmware callbacks.
