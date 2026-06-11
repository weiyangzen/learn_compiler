# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar5008_phy.c

Source group: `group-002753-ea22d9a36b78`
Grouped report: `Docs/researches/groups/group-002753-ea22d9a36b78_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar5008_phy.c`
- Purpose: implements PHY/RF control for the AR5008/AR9001/AR9002 family, especially channel programming, INI application, external-radio bank programming, ANI tuning, spur mitigation, radar/NF handling, and rate-to-power mapping.
- Important symbols:
  - Static bank tables `ar5416Bank0/1/2/3/7` plus `bank0...bank7` wrappers feed analog register programming.
  - `ar5008_write_bank6()` writes cached Bank6 analog data from `ah->analogBank6Data`.
  - `ar5008_hw_phy_modify_rx_buffer()` is the bit-“swizzle” helper for patching packed analog-bank fields.
  - `ar5008_hw_set_channel()` computes synthesizer fields from channel center frequency, handles Japan CCK special case at 2484 MHz, updates `AR_PHY(0x37)`, and records `ah->curchan`.
  - `ar5008_hw_spur_mitigate()` and `ar5008_hw_cmn_spur_mitigate()` translate EEPROM spur data into timing/mask register programming.
  - `ar5008_hw_set_rf_regs()` loads EEPROM-derived OB/DB values into Bank6 and writes RF banks for pre-AR9280 external-radio parts.
  - `ar5008_hw_process_ini()` is the main reset-time programming path: mode/common arrays, gain tables, per-chip overrides, channel regs, chain masks, txpower, RF regs.
  - `ar5008_hw_ani_control_new()` updates OFDM weak-signal detection, firstep, and spur-immunity registers from `ah->ani`.
  - `ar5008_hw_attach_phy_ops()` wires these functions into `ath_hw_private_ops` and seeds NF/radar defaults.
- Dependencies: relies on `hw.h`, `hw-ops.h`, `ar9002_phy.h`, register/macros like `REG_WRITE`, `REG_RMW_FIELD`, `AR_SREV_*`, channel predicates like `IS_CHAN_HT40`, EEPROM callbacks via `ah->eep_ops`, and INI arrays prepared elsewhere.
- Integration role: this is the family-generic PHY layer used by `ar9002_hw_attach_ops()`. Later AR9002-specific PHY code can extend it, but this file establishes the baseline reset/tune/calibration hooks.
- Risks:
  - Extremely revision-sensitive flow; wrong `AR_SREV_*` branch can program the wrong register tables or skip required analog-bank work.
  - Heavy use of magic bit positions and hard-coded register addresses makes maintenance error-prone.
  - `ar5008_hw_cmn_spur_mitigate()` contains dense manual mask packing; the `mask_m[48]` term in the `AR_PHY_BIN_MASK_2` composition looks visually irregular and deserves scrutiny when debugging spur masking.
  - Several routines assume valid `ini*` arrays and EEPROM callbacks were prepared earlier.
- Study notes: follow the reset path in order: `process_ini()` -> `override_ini()` -> `set_channel_regs()` -> `set_rf_regs()` -> `init_bb()`. For external radios, Bank6 caching/swizzling is the key mechanism.
