# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/rf.h

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/rf.h`
- Purpose: RF6052-specific declarations and limits.
- Important symbols: `RF6052_MAX_TX_PWR`, `RF6052_MAX_PATH`, and prototypes for RF bandwidth, CCK/OFDM TX power, and RF config functions.
- Dependencies: shared ieee80211/radio-path types.
- Integration role: narrow API used by `phy.c`, `hw.c`, and the common PHY layer via cfg ops.
- Risks: minimal; semantics depend on `rf.c`.
- Study notes: `RF6052_MAX_TX_PWR` is the saturation limit repeatedly enforced in TX power paths.
