# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9002_phy.c

Source group: `group-002754-1b4c2b66961d`
Grouped report: `Docs/researches/groups/group-002754-1b4c2b66961d_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9002_phy.c`
This file implements AR9002 PHY/RF control: channel synthesis, spur mitigation, on-chip linearization setup, PLL selection, noise-floor reads, antenna diversity, spectral scan, and TX99 test mode.

Important symbols/configuration:
- `ar9002_hw_set_channel()` computes synthesizer programming from `centers.synth_center`.
  - 2.4 GHz uses fractional mode and handles channel 14 specially.
  - 5 GHz selects integer vs fractional programming from EEPROM (`EEP_FRAC_N_5G`) and channel spacing.
- `ar9002_hw_spur_mitigate()` scans EEPROM modal spur slots, picks a matching spur near the current channel, then programs timing/mask/filter registers and calls `ar5008_hw_cmn_spur_mitigate()`.
- `ar9002_olc_init()` enables temperature-sense based OLC on later chips, or snapshots original TX gain table entries on AR9280-class hardware.
- `ar9002_hw_compute_pll_control()` derives PLL divider/reference settings from band and half/quarter-rate channel modes.
- `ar9002_hw_do_getnf()` reads per-chain CCA noise floor values; `ar9002_hw_set_nf_limits()` installs chip-specific min/max/nominal NF bounds.
- `ar9002_hw_antdiv_comb_conf_get/set()` expose antenna-combining configuration through `AR_PHY_MULTICHAIN_GAIN_CTL`.
- Under `CONFIG_ATH9K_BTCOEX_SUPPORT`, `ar9002_hw_set_bt_ant_diversity()` repurposes antenna-diversity and switch tables for BT/WLAN coexistence.
- Spectral scan support: `ar9002_hw_spectral_scan_config()`, `trigger()`, `wait()`.
- Test mode hooks: `ar9002_hw_tx99_start()` and `ar9002_hw_tx99_stop()`.

Dependencies and integration role:
- Depends on `hw.h`, `ar9002_phy.h`, EEPROM callbacks (`ah->eep_ops`), channel helpers, revision macros, and register buffering helpers.
- It is the PHY-private implementation installed by `ar9002_hw_attach_phy_ops()` into `ath_hw_private_ops` and `ath_hw_ops`.

Risks:
- Channel programming has several revision and band-specific branches; a wrong `fracMode/aModeRefSel/refDivA` choice breaks lock or tunes the wrong frequency.
- Channel 14 handling is split by chip generation: FIR table rewrite on later silicon vs toggling `AR_PHY_CCK_TX_CTRL_JAPAN` on older parts.
- Spur mitigation mixes signed frequency math, HT20/HT40 offsets, and fixed-point phase/frequency encodings; easy place for off-by-one or wrong-denominator bugs.
- Spectral scan count semantics differ by revision; the code explicitly masks the “endless” bit behavior.
- BT coexistence rewrites RF switch behavior and antenna selection, so side effects extend beyond pure PHY gain settings.

Study notes:
- Read alongside the register definitions in `ar9002_phy.h`; most logic is direct bitfield packing.
- The silicon revision predicates are the main control structure for behavior differences.
- `ar9002_hw_attach_phy_ops()` is the summary of what this file contributes to the driver.
