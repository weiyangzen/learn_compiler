## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9002_initvals.h`
This header is a data-only register programming catalog for AR9002-family chips. It defines many `static const u32` tables whose first column is a register address and remaining columns are per-mode values, typically `5G_HT20`, `5G_HT40`, `2G_HT40`, `2G_HT20`, or `allmodes`.

Important symbols/configuration:
- Per-chip baseline tables: `ar9280Modes_9280_2`, `ar9280Common_9280_2`, `ar9285Modes_9285_1_2`, `ar9285Common_9285_1_2`, `ar9287Modes_9287_1_1`, `ar9287Common_9287_1_1`, `ar9271Modes_9271`, `ar9271Common_9271`.
- Variant overlays for gain/power behavior: `*_fast_clock_*`, `*_backoff_*_rxgain_*`, `*_original_rxgain_*`, `*_high_power_tx_gain_*`, `*_original_tx_gain_*`, `*_normal_power_tx_gain_*`.
- Special-purpose tables: `ar9280PciePhy_clkreq_always_on_L1_9280`, `ar9287Common_normal_cck_fir_coeff_9287_1_1`, `ar9287Common_japan_2484_cck_fir_coeff_9287_1_1`, `ar9271Modes_9271_ANI_reg`.

Dependencies and integration role:
- Depends only on `u32` and naming conventions from the driver headers.
- Serves as the hardware initialization payload for MAC/PHY/RF setup; the rest of the driver selects the right table based on silicon revision, band, bandwidth, and power/rxgain policy.

Risks:
- These are effectively firmware-like constants; a wrong word or wrong table choice programs hardware incorrectly.
- Many tables encode near-duplicate address ranges with subtle differences, so revision/mode dispatch must be exact.
- Repeated addresses within a sequence, especially PCIe PHY programming entries, imply ordered writes matter.

Study notes:
- Treat each table as a register script.
- Read by family: baseline/common first, then rxgain/txgain alternatives, then special cases like CCK FIR and ANI.
- The dense address ranges around `0x9800`, `0xa200`, `0xa300`, `0x7800` map to PHY, gain, and analog tuning areas.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9002_mac.c`
This file implements AR9002 MAC-layer hardware ops for RX enable, interrupt decoding, TX descriptor construction/parsing, and RX descriptor setup.

Important symbols/configuration:
- `ar9002_hw_get_isr()` is the central interrupt handler frontend. It handles:
  - async/sync interrupt cause flow for non-`AR_SREV_9100`,
  - RAC vs non-RAC register layouts,
  - beacon misc sub-interrupts via `AR_ISR_S2`,
  - TX queue status extraction into `ah->intr_txqs`,
  - generic timer interrupt decoding via `AR_ISR_S5`,
  - fatal PCI/host interface error promotion to `ATH9K_INT_FATAL`.
- `ar9002_set_txdesc()` fills `struct ar5416_desc` from `struct ath_tx_info`, including aggregation state, rate series, RTS/CTS, key index, per-rate power, and first/middle/last buffer distinctions.
- `ar9002_hw_proc_txdesc()` parses completion status, retry/failure causes, BA bitmap info, RSSI/EVM, and adapts trigger level on underruns.
- `ath9k_hw_setuprxdesc()` is exported and initializes RX descriptors with buffer length and interrupt request bits.
- `ar9002_hw_attach_mac_ops()` wires these functions into `struct ath_hw_ops`.

Dependencies and integration role:
- Strongly coupled to `hw.h` definitions: register accessors (`REG_READ/WRITE`), silicon revision predicates, descriptor layouts, bitfield helpers (`MS`, `SM`), interrupt enums, and status flags.
- Sits between higher-level ath9k queue logic and raw descriptor/register programming.

Risks:
- Interrupt ack/clear behavior differs materially between RAC and non-RAC hardware; clearing the wrong register would lose interrupts or retrigger them.
- `ar9002_set_txdesc()` relies on exact aggregation state transitions; incorrect `is_first/is_last/aggr` combinations can corrupt hardware interpretation.
- `READ_ONCE`/`WRITE_ONCE` use shows concurrent DMA visibility matters; descriptor field ordering is not arbitrary.
- `ar9002_hw_proc_txdesc()` treats underruns as tuning signals by calling `ath9k_hw_updatetxtriglevel()`, so status parsing affects runtime stability.

Study notes:
- Follow the lifecycle: fill TX desc -> hardware transmits -> parse TX status.
- Compare first-buffer and continuation-buffer paths in `ar9002_set_txdesc()`; most control fields are only valid on the first descriptor.
- `ar9002_hw_get_isr()` is a good map of chip-generation differences inside the MAC block.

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
