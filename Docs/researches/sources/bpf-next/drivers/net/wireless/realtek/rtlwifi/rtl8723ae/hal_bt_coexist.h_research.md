# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_bt_coexist.h

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_bt_coexist.h`
Purpose: BT coexistence constants, state-bit definitions, thresholds, and helper prototypes.

Important symbols/configuration:
- Defines coexistence state bitmaps (`BT_COEX_STATE_*`) used across DM/BTC logic.
- Provides BT RSSI state encodings, PTA/TDMA mode constants, profile/mechanism IDs, and `BTINFO_B_*` C2H flag bits.
- Exposes helper prototypes for coexistence control and status checks.

Dependencies: includes shared rtlwifi types.

Integration role: shared contract between coexistence policy (`hal_btc.c`), helper implementation (`hal_bt_coexist.c`), and the DM watchdog.

Risks:
- State space is large and encoded in bitmaps rather than typed structs/enums, making invalid combinations easy.
- Similar names for “profile”, “mechanism”, “state”, and “info” bits are easy to mix up.

Study notes: keep this open when reading `hal_btc.c`; most policy branches are toggling these bits.
