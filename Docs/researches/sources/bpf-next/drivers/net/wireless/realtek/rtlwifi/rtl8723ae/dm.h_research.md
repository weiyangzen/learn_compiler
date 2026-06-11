# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/dm.h

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/dm.h`
Purpose: public constants and prototypes for RTL8723AE dynamic-mechanism code.

Important symbols/configuration:
- Thresholds for DIG, bandwidth switching, TX high-power levels, and BT-related RSSI state macros.
- Enumerations for DIG operations, 1R/2R CCA, RF-save state, antenna selection.
- `GET_UNDECORATED_AVERAGE_RSSI()` macro centralizes RSSI source selection by mode.

Dependencies: relies on generic bitfield helpers like `BIT_OFFSET_LEN_MASK_32` from included headers.

Integration role: shared control-plane constants used by `dm.c` and BT coexist code.

Risks:
- Threshold values are policy encoded as macros; tuning changes require rebuilds and can affect multiple subsystems.
- Similar-sounding BT RSSI-state macros in DM and coexist code invite confusion.

Study notes: useful as a glossary for interpreting watchdog decisions in `dm.c`.
