# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/stf.c

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/stf.c`
- Purpose: manages spatial transmit formatting: antenna/core selection, chain count changes, STBC/SISO/CDD policy, and temperature-driven TX-chain throttling.
- Key symbols: `txcore_default[]`; `brcms_c_tempsense_upd()`, `brcms_c_stf_ss_algo_channel_get()`, `brcms_c_stf_txchain_set()`, `brcms_c_stf_ss_update()`, `brcms_c_stf_phy_chain_calc()`, and helper `_brcms_c_stf_phy_txant_upd()`.
- Dependencies/integration: depends on PHY HAL, channel macros, rate helpers, `main.h`, and low-level MAC helpers like `brcms_b_txant_set()`; updates beacon/probe response behavior when STBC/RX/TX-ant settings change.
- Risks/study notes: many rules are PHY-revision-specific, especially NPHY rev 3-6 handling; `force` parameter in `brcms_c_stf_txchain_set()` is unused in visible code; chain and antenna semantics vary between legacy and 11n PHYs, so this file is a key place to study hardware-specific behavior.
