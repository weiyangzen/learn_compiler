## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c`

This chunk is the opening of the Broadcom `brcmsmac` N-PHY implementation. The visible code is mostly register-access helpers, calibration constants, hardware data structures, and large per-channel radio/PHY tuning tables. No executable functions are visible in this chunk.

Purpose: support N-PHY radio setup/calibration for Broadcom wireless hardware by encoding revision-specific thresholds, gain tables, channel frequency mappings, and register programming values.

Important symbols/configuration:
- `READ_RADIO_REG2/3/4`, `WRITE_RADIO_REG2/3/4`, `WRITE_RADIO_SYN`: token-pasting macros that form radio register names based on radio type, register namespace, and core.
- `NPHY_*` constants: noise/ACI thresholds, RSSI calibration targets, PAPD table sizes, temperature limits, RX/TX calibration tone settings, gain limits, and chip-specific control bits.
- `struct nphy_iqcal_params`, `struct nphy_txiqcal_ladder`, `struct nphy_ipa_txcalgains`, `struct nphy_papd_restore_state`, `struct nphy_ipa_txrxgain`: local calibration/gain state carriers.
- `nphy_ipa_rxcal_gaintbl_*`: static IPA RX calibration gain tables split by band and revision.
- `struct chan_info_nphy_2055`, `struct chan_info_nphy_radio205x`, `struct chan_info_nphy_radio2057`, `struct chan_info_nphy_radio2057_rev5`, `struct nphy_sfo_cfg`: table layouts for radio synthesizer, RX/TX tune, and PHY bandwidth values.
- `chan_info_nphy_2055`, `chan_info_nphyrev3_2056`, `chan_info_nphyrev4_2056_A1`, `chan_info_nphyrev5_2056v5`, `chan_info_nphyrev6_2056v6`, `chan_info_nphyrev5n6_2056v7`, `chan_info_nphyrev6_2056v8`, `chan_info_nphyrev6_2056v11`: dense static channel tables for 2.4 GHz and 5 GHz channels. The chunk ends while `chan_info_nphyrev6_2056v11` is still being initialized.
- `NPHY_IPA_REV4_txdigi_filtcoeffs`: digital filter coefficient table; it is typed as `u16` but includes negative constants, so values intentionally wrap into unsigned 16-bit representation.

Dependencies:
- Linux kernel headers: `kernel.h`, `delay.h`, `cordic.h`.
- Broadcom/mac80211 driver internals: `brcm_hw_ids.h`, `aiutils.h`, `chipcommon.h`, `pmu.h`, `d11.h`, `phy_shim.h`, plus local PHY/radio/table headers.
- Register IO helpers such as `read_radio_reg`, `write_radio_reg`, and `read_phy_reg` are used by macros but defined elsewhere.

Integration role:
- This file is part of the `brcmsmac` PHY layer and appears to supply low-level N-PHY radio calibration and channel programming data.
- The table layouts are tightly coupled to radio revisions such as 2055/2056/2057 and PHY revisions. Later code likely selects one table based on detected hardware revision, but that selection logic is not visible here.
- The `PHY_BW*` fields in channel tables likely feed PHY bandwidth/timing register programming for each channel.

Risks:
- The register macros rely on C preprocessor token construction; small naming mismatches in headers will become compile failures or wrong-register access if constants collide.
- The large positional initializers are fragile: struct field order and table column order must remain synchronized.
- Hardware tables contain many magic values with no inline derivation; review requires comparing against vendor data or known-good hardware behavior.
- Signed-looking filter coefficients in `u16` arrays are intentional-looking but easy to misread during refactors.
- Channel tables mix 2.4 GHz and 5 GHz entries and revision variants; incorrect table selection could silently degrade RF behavior.

Study notes:
- Treat this chunk as hardware bring-up data, not ordinary business logic.
- Start by mapping each table struct field to its corresponding initializer column before comparing revisions.
- Pay attention to duplicated core0/core1 fields in `chan_info_nphy_radio205x`; many values are mirrored but not always identical.
- The visible code establishes the constants and data model needed by later calibration/channel-setting functions, which are outside this chunk.
