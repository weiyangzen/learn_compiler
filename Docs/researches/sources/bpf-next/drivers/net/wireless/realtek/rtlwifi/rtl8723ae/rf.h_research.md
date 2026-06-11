# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/rf.h

Source group: `group-002873-dfb019c00ee7`
Grouped report: `Docs/researches/groups/group-002873-dfb019c00ee7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/rf.h`
Purpose: small public header for RF6052-specific functions.

Important symbols/configuration:
- `RF6052_MAX_TX_PWR` cap.
- Prototypes for RF bandwidth setting, CCK/OFDM txpower programming, and RF config.

Dependencies:
- Used by `phy.c` and possibly other RTL8723AE modules.

Integration role:
- Minimal interface between generic PHY code and RF6052-specific backend.

Risks:
- Very thin; most semantics are implicit in implementation.

Study notes:
- Serves mostly as an index into `rf.c`.
