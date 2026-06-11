## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800lib.c`

This chunk covers late-stage RT2800 RF/BBP initialization, calibration, EEPROM handling, hardware probing, and several exported mac80211 callbacks for the Ralink/MediaTek `rt2x00` wireless driver family.

Purpose:
- Initializes RFCSR/BBP state for chip variants including `RT5390`, `RT5392`, `RT5592`, and `RT6352`.
- Performs sensitive RF calibration flows: TX DC, R calibration, RX DCOC, RX IQ, LOFT/IQ, and bandwidth filter calibration.
- Reads and validates EEPROM/efuse/nvmem configuration.
- Probes supported RF/RT chipsets, channel tables, HT capabilities, antenna chains, power tables, and device capability flags.
- Exports radio enable/disable and mac80211 integration callbacks.

Important symbols and configuration:
- RF init functions: `rt2800_init_rfcsr_5390`, `rt2800_init_rfcsr_5392`, `rt2800_init_rfcsr_5592`, `rt2800_init_rfcsr_6352`, dispatched by `rt2800_init_rfcsr`.
- Calibration functions: `rt2800_calibration_rt6352`, `rt2800_r_calibration`, `rt2800_rf_self_txdc_cal`, `rt2800_rxdcoc_calibration`, `rt2800_rxiq_calibration`, `rt2800_loft_iq_calibration`, `rt2800_bw_filter_calibration`.
- EEPROM paths: `rt2800_efuse_detect`, `rt2800_read_eeprom_efuse`, `rt2800_read_eeprom_nvmem`, `rt2800_validate_eeprom`, `rt2800_init_eeprom`.
- Hardware probing: `rt2800_probe_rt`, `rt2800_probe_hw_mode`, `rt2800_probe_hw`.
- Exported runtime APIs: `rt2800_enable_radio`, `rt2800_disable_radio`, `rt2800_get_key_seq`, `rt2800_set_rts_threshold`, `rt2800_conf_tx`, `rt2800_get_tsf`, `rt2800_ampdu_action`, `rt2800_get_survey`.
- Static channel tables: `rf_vals`, `rf_vals_3x`, `rf_vals_3x_xtal20`, `rf_vals_3853`, `rf_vals_5592_xtal20`, `rf_vals_5592_xtal40`, `rf_vals_7620`.
- Capability/config flags include `CAPABILITY_EXTERNAL_PA_TX0`, `CAPABILITY_EXTERNAL_PA_TX1`, `CAPABILITY_EXTERNAL_LNA_BG`, `CAPABILITY_BT_COEXIST`, `CAPABILITY_POWER_LIMIT`, `CAPABILITY_VCO_RECALIBRATION`, `REQUIRE_FIRMWARE`, `REQUIRE_DMA`, and `REQUIRE_TXSTATUS_FIFO`.

Dependencies:
- Heavy dependence on local RT2x00 helpers visible by name: `rt2800_register_read/write`, `rt2800_rfcsr_read/write`, banked RFCSR accessors, BBP accessors, EEPROM helpers, MCU request helpers, and wait helpers.
- Uses Linux kernel primitives and APIs: `mutex_lock`, `msleep`, `usleep_range`, `udelay`, `kzalloc_objs`, `kfree`, `memcpy`, `test_bit`, `__set_bit`, `WARN_ON_ONCE`, `EXPORT_SYMBOL_GPL`.
- Integrates with mac80211 through `ieee80211_hw`, `ieee80211_vif`, AMPDU actions, survey reporting, HT capability fields, and WMM queue configuration.
- Uses nvmem API through `nvmem_cell_get`, `nvmem_cell_read`, and `nvmem_cell_put`.

Integration role:
- `rt2800_probe_hw` is the main visible probe path: detect RT chipset, validate EEPROM, initialize EEPROM-derived state, set GPIO rfkill direction, derive hardware mode, then set driver capabilities and requirements.
- `rt2800_enable_radio` is the main bring-up path: initialize MAC registers, wait for BBP/RF, signal firmware, initialize BBP/RFCSR, enable TX/RX DMA, enable TX/RX, then configure LEDs through MCU requests.
- RF channel tables feed `rt2800_probe_hw_mode`, which selects supported bands/channels by RF chipset and crystal configuration.
- Calibration routines are tightly coupled to RT6352 initialization and write many magic RF/BBP/MAC register values while saving/restoring state.

Risks:
- Calibration code has many hardware magic constants, long polling loops, and stateful register save/restore sequences; missed restoration or early-exit paths could leave RF/BBP/MAC state corrupted.
- Some loops poll hardware without returning explicit failure, only warning on timeout, so degraded calibration may silently continue.
- `rt2800_rxiq_calibration` contains complex signed arithmetic and thresholding; intermediate values like `si - mi * mi` are treated as unsigned in places, which should be studied carefully before modification.
- EEPROM validation mutates invalid/default fields in memory; behavior depends on `0xffff`, `0xff`, and range checks.
- `rt2800_efuse_read` writes into `rt2x00dev->eeprom[i + 6]` after reading 4 data registers, so callers must preserve the visible stride contract of 8 `u16` words.
- `rt2800_get_survey` indexes `rt2x00dev->chan_survey[idx]` before adjusting `idx` for 5 GHz; worth checking against full-file context if survey layout is per combined channel index.

Study notes:
- Treat this chunk as hardware programming code, not algorithmic business logic; register ordering and delays are part of the ABI with silicon.
- Start from `rt2800_probe_hw` and `rt2800_enable_radio` to understand lifecycle, then drill into RF-specific dispatch and calibration.
- For RT6352, read `rt2800_init_rfcsr_6352` together with `rt2800_calibration_rt6352`; initialization and calibration are interleaved by design.
- For channel support, compare `chip.rf` selection in `rt2800_init_eeprom` with table selection in `rt2800_probe_hw_mode`.
- Before changing any calibration routine, map every saved register to its restore write and check all `goto`/timeout paths.
