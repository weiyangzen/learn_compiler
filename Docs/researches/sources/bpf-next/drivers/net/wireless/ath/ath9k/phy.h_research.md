# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/phy.h

Source group: `group-002763-f1b1fb13675c`
Grouped report: `Docs/researches/groups/group-002763-f1b1fb13675c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/phy.h`
Purpose: small PHY register/constants header. It defines channel-selection arithmetic, a few PHY register addresses/bitfields, and the LNA-combination enum used by antenna diversity logic.

Important symbols/configuration:
- Channel selectors: `CHANSEL_DIV`, `CHANSEL_2G()`, `CHANSEL_5G()`.
- Register base/macros: `AR_PHY_BASE`, `AR_PHY(_n)`, `AR_PHY_PLL_CONTROL`, `AR_PHY_PLL_MODE`, `AR_PHY_CHIP_ID`.
- Power/gain bitfields: `AR_PHY_TX_PWRCTRL_TX_GAIN_TAB_MAX`, `AR_PHY_TX_GAIN_CLC`, `AR_PHY_TX_GAIN`.
- Spur/CLC bits: `AR_PHY_CLC_TBL1`, `AR_PHY_CLC_I0`, `AR_PHY_CLC_Q0`, `AR_PHY_TIMING11_SPUR_FREQ_SD`.
- `enum ath9k_ant_div_comb_lna_conf`.

Dependencies:
- Intended for inclusion by PHY calibration/tuning code elsewhere, not self-contained.
- Bitfields rely on shared `SM/MS` style helpers.

Integration role:
- Provides register/bit constants for lower-level PHY programming and antenna-diversity algorithms.
- The enum is part of the conceptual contract for LNA combination state.

Risks:
- This is effectively hardware ABI data; incorrect constants would corrupt PHY programming.
- Sparse header means semantics live in consumers; use with caller context only.

Study notes:
- Minimal file; read only alongside actual PHY manipulation code.
- The LNA enum helps interpret antenna-diversity paths referenced from RX handling.
