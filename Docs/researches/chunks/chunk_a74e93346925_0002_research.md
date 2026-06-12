# Chunk Research: chunk_a74e93346925_0002

Source path: `sources/linux/drivers/net/wireless/ralink/rt2x00/rt2800lib.c`
Line range: 8258-12346

## Scope

This chunk covers the tail of RFCSR initialization code, RT5390/RT5392/RT5592/RT6352 RF setup, RT6352 calibration helpers, radio enable/disable, EEPROM/efuse/nvmem loading and validation, hardware probing, channel tables, and the mac80211 callback exports at the end of `rt2800lib.c`. The first visible lines are inside a function that began in the previous chunk; the last visible lines are module metadata and the end of the file.

## APIs and Entry Points

Exported driver-library APIs in this chunk:

- `rt2800_enable_radio()` initializes MAC registers, wakes BBP/RF, sends MCU boot/current commands, initializes BBP and RFCSR state, enables TX/RX DMA and MAC RX/TX, and pushes LED configuration to the MCU.
- `rt2800_disable_radio()` disables WPDMA, waits for DMA readiness, then clears MAC TX/RX enable bits.
- `rt2800_efuse_detect()` reports whether efuse storage is present, using RT3290-specific efuse control offsets when needed.
- `rt2800_read_eeprom_efuse()` iterates over efuse words and fills `rt2x00dev->eeprom`.
- `rt2800_read_eeprom_nvmem()` reads an `eeprom` nvmem cell, validates its length against `ops->eeprom_size`, and copies it into `rt2x00dev->eeprom`.
- `rt2800_probe_hw()` is the main hardware probe path for this file section: probe RT chip ID, validate/read EEPROM, initialize EEPROM-derived runtime state, configure rfkill GPIO, build hardware mode data, and set capability/requirement flags.
- `rt2800_get_key_seq()` reads TKIP IV/EIV state from hardware for mac80211.
- `rt2800_set_rts_threshold()` updates RTS threshold and toggles RTS-threshold enable bits across protection registers.
- `rt2800_conf_tx()` delegates queue validation to `rt2x00mac_conf_tx()` and mirrors WMM/EDCA queue parameters into hardware registers for the four WMM queues.
- `rt2800_get_tsf()` reads the 64-bit TSF timer from two registers.
- `rt2800_ampdu_action()` handles mac80211 AMPDU state transitions, mostly accepting RX setup, returning immediate TX start, and completing TX stop callbacks.
- `rt2800_get_survey()` returns channel survey timing from `rt2x00dev->chan_survey`, refreshing counters when `idx == 0`.

Important static APIs:

- RFCSR initializers: `rt2800_init_rfcsr_5390()`, `rt2800_init_rfcsr_5392()`, `rt2800_init_rfcsr_5592()`, `rt2800_init_rfcsr_6352()`, and dispatcher `rt2800_init_rfcsr()`.
- RT6352 calibration pipeline: `rt2800_calibration_rt6352()` orchestrates restore/setup, R calibration, TX DC calibration, RX DCOC, bandwidth filter calibration, LOFT/IQ calibration, final RXDCOC/RXIQ calibration, and PA/LNA-specific post-calibration writes.
- Calibration helpers: `rt2800_rf_self_txdc_cal()`, `rt2800_r_calibration()`, `rt2800_rxdcoc_calibration()`, `rt2800_rxiq_calibration()`, `rt2800_loft_iq_calibration()`, `rt2800_bw_filter_calibration()`, plus FFT/sqrt/search helpers.
- EEPROM helpers: `rt2800_validate_eeprom()`, `rt2800_init_eeprom()`, `rt2800_get_txmixer_gain_24g()`, and `rt2800_get_txmixer_gain_5g()`.
- Probe helpers: `rt2800_probe_rt()` and `rt2800_probe_hw_mode()`.

## Control Flow

RF initialization is chip-specific. `rt2800_init_rfcsr()` first diverts 305x SoC devices to `rt2800_init_rfcsr_305x_soc()` from an earlier chunk, then switches on `rt2x00dev->chip.rt` to call per-chip RFCSR setup. The RT539x and RT5592 initializers are mostly fixed register programming with revision, USB, and crystal-clock conditionals. The RT6352 initializer programs central RF, channel, and DC calibration banks, then invokes the RT6352 calibration sequence.

The RT6352 calibration path is stateful and destructive while it runs. Most helpers snapshot BBP, RFCSR, MAC, bypass, and power-pin registers, force TX/RX idle through `MAC_SYS_CTRL` and `rt2800_wait_bbp_rf_ready()`, write temporary loopback/tone/calibration values, poll hardware completion bits, derive correction values, write final calibration coefficients, and restore saved state. `rt2800_loft_iq_calibration()` has two major phases: LOFT DC search across two chains and three ALC indexes, then IQ imbalance search across two chains. Both phases use tone generation plus FFT power measurements to minimize error values.

`rt2800_enable_radio()` is the runtime bring-up sequence. It requires WPDMA readiness and register initialization, waits for BBP/RF readiness, boots firmware through MCU mailbox registers, waits for BBP readiness, initializes BBP/RFCSR, optionally sends USB current calibration on older USB chips, enables MAC TX first, enables WPDMA TX/RX DMA, enables MAC RX, then sends LED config words read from EEPROM.

EEPROM flow starts in `rt2800_probe_hw()`: `rt2800_probe_rt()` reads `MAC_CSR0` or `MAC_CSR0_3290`, maps RT5390 SoC devices to RT6352, and stores chip revision. `rt2800_validate_eeprom()` calls the bus-specific `rt2800_read_eeprom()` wrapper, installs the MAC address, normalizes unset or out-of-range EEPROM fields, writes sanitized values back into the in-memory EEPROM image, and seeds mixer gain fields in driver data. `rt2800_init_eeprom()` identifies the RF chip, antenna defaults, external LNA/PA, hardware radio, Bluetooth coexistence, frequency offset, LED state, and power limit capability.

`rt2800_probe_hw_mode()` maps the RF chip to one of the static channel tables in this chunk, configures mac80211 hardware flags and retry/report settings, builds HT capabilities from TX/RX chain counts, allocates per-channel info and survey arrays, copies EEPROM default powers, and enables VCO recalibration for RF families that need it.

The final mac80211 callbacks are narrow register adapters. They do not perform broad driver state setup, but they depend on the probe and radio-enable paths having initialized `rt2x00dev`, queues, EEPROM-derived channel tables, and survey storage.

## State and Data

Persistent driver state mutated in this chunk includes:

- `rt2x00dev->eeprom`, filled from efuse or nvmem and then sanitized in memory.
- `rt2x00dev->chip.rt`, `chip.rev`, and `chip.rf`, set from hardware and EEPROM.
- `rt2x00dev->default_ant`, including chain counts and selected default antennas.
- `rt2x00dev->freq_offset`, later used by RFCSR initialization.
- `rt2x00dev->cap_flags`, including external LNA/PA, hardware button, Bluetooth coexistence, power limit, HW crypto, link tuning, firmware/DMA/tasklet requirements, watchdog restart support, and VCO recalibration.
- `rt2x00dev->spec`, including channel table pointer, channel count, band mask, HT capabilities, MCS masks, and allocated `channels_info`.
- `rt2x00dev->chan_survey`, allocated in probe and consumed by `rt2800_get_survey()`.
- `struct rt2800_drv_data` calibration fields: `tx_calibration_bw20`, `tx_calibration_bw40`, `rx_calibration_bw20`, `rx_calibration_bw40`, `txmixer_gain_24g`, and `txmixer_gain_5g`.
- mac80211-visible `hw` fields such as retry limits, max rate reporting, wiphy power-save default, and hardware capability flags.

Large static channel tables are defined for RF28xx, RF3xxx, RF3xxx 20 MHz crystal, RF3853, RF5592 20/40 MHz crystal, and RF7620. These tables are selected by `rt2800_probe_hw_mode()` and become the source for mac80211 band/channel registration.

Hardware state is heavily manipulated through MAC registers, BBP registers, banked RFCSR registers, RF channel registers, and RF DC calibration registers. Many writes are hard-coded vendor calibration constants. Several functions save and restore register state locally, but some final writes intentionally persist calibration or RF setup results.

## Dependencies

This chunk depends on local helpers and definitions outside the visible range:

- Register accessors and polling helpers: `rt2800_register_read/write`, locked variants, multiread, `rt2800_regbusy_read()`, `rt2800_wait_wpdma_ready()`, `rt2800_wait_bbp_rf_ready()`, `rt2800_wait_bbp_ready()`, and `rt2800_disable_wpdma()`.
- BBP/RF helpers: `rt2800_bbp_read/write`, `rt2800_bbp_dcoc_read/write`, `rt2800_rfcsr_read/write`, banked/channel/DCCAL variants, `rt2800_rf_init_calibration()`, `rt2800_freq_cal_mode1()`, `rt2800_normal_mode_setup_5xxx()`, and `rt2800_led_open_drain_enable()`.
- EEPROM and field helpers: `rt2800_eeprom_read/write/addr`, `rt2800_read_eeprom()`, `rt2x00_get_field*()`, `rt2x00_set_field*()`, `rt2x00_set_rt()`, `rt2x00_set_rf()`, and chipset/revision predicates.
- Kernel/mac80211 APIs: `nvmem_cell_get/read/put`, `ieee80211_hw_set()`, `SET_IEEE80211_DEV()`, `SET_IEEE80211_PERM_ADDR()`, `ieee80211_stop_tx_ba_cb_irqsafe()`, `mutex_lock()`, `kzalloc_objs()`, `kfree()`, sleeps/delays, and exported-symbol/module macros.
- Constants and structures from headers or earlier code: RF/RT chip IDs, EEPROM offsets/fields, register offsets/fields, capability bits, `struct rf_reg_pair`, `struct rf_channel`, `struct channel_info`, `struct rt2800_drv_data`, `RF_ALC_NUM`, `CHAIN_NUM`, `CHAIN_0`, and `CHAIN_1`.

## Risks and Edge Cases

- The chunk starts mid-function at line 8258, so the setup context for those first RFCSR writes is in the previous chunk.
- Calibration routines contain many magic register constants with limited local documentation. Incorrect ordering or missing restore writes can leave RF/BBP/MAC state inconsistent.
- Several busy waits continue after timeout with only a warning, especially calibration waits. That may allow later calibration math to run on incomplete measurements.
- `rt2800_do_fft_accumulation()` waits while BBP register 159 remains `0x9b` without an explicit iteration limit in this chunk, unlike other calibration loops.
- Calibration math uses signed/unsigned conversions and bounded bit fields. Examples include RXIQ variance calculations, phase/gain imbalance clamping, DC search wraparound with masks, and R-calibration conversion of negative values into `u8`.
- `rt2800_validate_eeprom()` appears to set `EEPROM_EXT_LNA2_A1` when validating the `EEPROM_EXT_LNA2_A2` field, which is a visible copy/paste risk unless intentional due to field aliasing outside this chunk.
- `rt2800_probe_hw_mode()` assumes `spec->channels` is set by the RF switch; unknown or unsupported RF values fail with `-ENODEV`, but RF validation and RF-to-table coverage are split between `rt2800_init_eeprom()` and this function.
- Allocation in `rt2800_probe_hw_mode()` has a two-step failure path; `channels_info` is assigned only after both allocations succeed, and `info` is freed if survey allocation fails.
- `rt2800_get_survey()` indexes `rt2x00dev->chan_survey` before validating `idx` against available bands. It later validates band/channel bounds, but the early pointer calculation relies on callers using valid nonnegative indices.
- `rt2800_conf_tx()` ignores queues with index `>= 4` after library validation because only WMM queues map to these hardware registers.
- `rt2800_ampdu_action()` rejects aggregation for stations with `wcid > WCID_END` to avoid ambiguous TX status reporting; this is a behavior constraint visible to higher layers.

## Unresolved Cross-Chunk References

- The exact function containing lines 8258-8294 begins in the previous chunk; only its final RFCSR/BBP writes and RF rescale sequence are visible here.
- Per-chip RFCSR initializers called by the dispatcher but not defined here include `rt2800_init_rfcsr_305x_soc()`, `rt2800_init_rfcsr_30xx()`, `rt2800_init_rfcsr_3290()`, `rt2800_init_rfcsr_3352()`, `rt2800_init_rfcsr_3390()`, `rt2800_init_rfcsr_3883()`, `rt2800_init_rfcsr_3572()`, `rt2800_init_rfcsr_3593()`, and `rt2800_init_rfcsr_5350()`.
- `rt2800_init_bbp()`, `rt2800_init_registers()`, `rt2800_mcu_request()`, LED initialization helpers, survey update logic, queue library behavior, and core EEPROM read dispatch are outside this chunk.
- Constants defining register fields, chip IDs, EEPROM layout, capability bits, and structures are mostly declared in headers or earlier file sections.
- There is no next chunk dependency after line 12346 for this source file; module metadata closes the file.
