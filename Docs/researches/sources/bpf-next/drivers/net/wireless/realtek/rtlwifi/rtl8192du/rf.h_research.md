# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/rf.h

Source group: `group-002869-60a6ed40fa8e`
Grouped report: `Docs/researches/groups/group-002869-60a6ed40fa8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/rf.h`
- Purpose: RF-side public interface for RTL8192DU.
- Important symbols/config: exposes the RF6052 configurator and the sibling-PHY power helpers.
- Dependencies: only `struct ieee80211_hw` and `bool`.
- Integration role: lets `phy.c` call into `rf.c` without depending on its internals.
- Risks: minimal; the real risk is that these helpers manipulate shared hardware state outside their own file.
- Study notes: read alongside `rf.c`; the three prototypes map directly to that file’s only exported behaviors.
