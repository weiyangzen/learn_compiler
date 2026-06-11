# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9002_phy.h

Source group: `group-002754-1b4c2b66961d`
Grouped report: `Docs/researches/groups/group-002754-1b4c2b66961d_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9002_phy.h`
This header defines AR9002 PHY register addresses, bit masks, shifts, and chip-specific calibration/noise-floor constants. It is the symbolic register map consumed by `ar9002_phy.c` and related code.

Important symbols/configuration:
- Register blocks:
  - PHY control/timing: `AR_PHY_TURBO`, `AR_PHY_TIMING*`, `AR_PHY_ACTIVE`, `AR_PHY_SYNTH_CONTROL`, `AR_PHY_PLL_CTL`.
  - Detection/CCA: `AR_PHY_CCA`, `AR_PHY_EXT_CCA`, `AR_PHY_FIND_SIG*`, `AR_PHY_SFCORR*`.
  - Spectral/radar: `AR_PHY_SPECTRAL_SCAN`, `AR_PHY_RADAR_0/1`, mask/timing registers.
  - 2 GHz CCK/OFDM controls: `AR_PHY_CCK_TX_CTRL`, `AR_PHY_CCK_DETECT`, `AR_PHY_GAIN_2GHZ`.
  - TX power/gain tables: `AR_PHY_TX_PWRCTRL*`, `AR_PHY_TX_GAIN_TBL1`, `AR_PHY_TPCRG*`.
  - Antenna diversity / BT coexistence: `AR_PHY_MULTICHAIN_GAIN_CTL`, `ATH_BT_COEX_*`.
- Bitfield helpers are expressed as `MASK` plus `_S` shift macros, matching the `MS`/`SM` style used in C code.
- Chip-specific NF envelopes: `AR_PHY_CCA_*_{9280,9285,9271,9287}_*GHZ`.

Dependencies and integration role:
- Requires only common kernel preprocessing and the bitfield helper conventions supplied elsewhere.
- This is the ABI-like contract between driver logic and hardware registers; most AR9002 PHY code is meaningless without it.

Risks:
- The header mixes multiple chip generations and alias-like registers with similar names; using the wrong generation-specific mask will silently misprogram hardware.
- Some register names overlap conceptually across bands/chains with different encodings, so “same feature” does not always mean same bit layout.
- Numeric constants here are hardware-facing and effectively immutable; mistakes propagate into channel setup, CCA thresholds, TX power, radar, and spur mitigation.

Study notes:
- Group the macros by subsystem rather than by file order; the header is large but internally structured by register range.
- Follow `_S` shift macros with their masks to decode how `SM()`/`MS()` calls in the C files pack values.
- The NF constants at the end explain the revision-based branches in `ar9002_hw_set_nf_limits()`.
