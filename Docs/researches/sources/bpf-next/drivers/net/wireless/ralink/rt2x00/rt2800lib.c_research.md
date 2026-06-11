# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800lib.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800lib.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800lib.c/chunk-c4f0d804b0cc-00001-of-00002_research.md` |
| 2 | 262144-391851 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800lib.c/chunk-c4f0d804b0cc-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c4f0d804b0cc-00001-of-00002`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800lib.c`

**Purpose:**  
This chunk is the core shared implementation for Ralink/MediaTek RT2800-family wireless devices in the `rt2x00` driver stack. It handles indirect BBP/RF/RFCSR/MCU register access, EEPROM layout mapping, firmware validation/loading, TX/RX descriptor processing, watchdog recovery, beacon programming, crypto key/WCID programming, station tracking, channel/RF calibration, TX power control, link tuning, and large parts of hardware initialization.

**Important symbols and configuration:**

- `modparam_watchdog`: module parameter controlling hang/DMA watchdog behavior using `RT2800_WATCHDOG_*` flags.
- `WAIT_FOR_BBP`, `WAIT_FOR_RFCSR`, `WAIT_FOR_RFCSR_MT7620`, `WAIT_FOR_RF`, `WAIT_FOR_MCU`: wrappers around busy-bit polling via `rt2800_regbusy_read()`.
- `rt2800_bbp_read/write()`, `rt2800_rfcsr_read/write()`, `rt2800_rf_write()`: serialized low-level indirect register access through `csr_mutex`.
- `rt2800_eeprom_map` and `rt2800_eeprom_map_ext`: logical EEPROM word to hardware offset maps, selected for RT3593/RT3883 versus other chips.
- Firmware path: `rt2800_check_firmware_crc()`, `rt2800_check_firmware()`, `rt2800_load_firmware()`.
- TX/RX path: `rt2800_write_tx_data()`, `rt2800_process_rxwi()`, `rt2800_txdone_entry()`, `rt2800_txdone()`, timeout/no-status helpers.
- Watchdog path: `rt2800_watchdog_hung()`, `rt2800_watchdog_dma_busy()`, `rt2800_watchdog()`.
- Beacon path: `rt2800_write_beacon()`, `rt2800_clear_beacon()`, `rt2800_update_beacons_setup()`.
- Crypto/station path: `rt2800_config_shared_key()`, `rt2800_config_pairwise_key()`, `rt2800_sta_add()`, `rt2800_sta_remove()`.
- Radio/channel path: many chip/RF-specific `rt2800_config_channel_rf*()` functions plus central `rt2800_config_channel()`.
- TX power path: `rt2800_config_txpower_rt28xx()`, `rt2800_config_txpower_rt3593()`, `rt2800_config_txpower_rt6352()`.
- Initialization path: `rt2800_init_registers()`, `rt2800_init_bbp_*()`, `rt2800_init_rfcsr_*()`.

**Dependencies and integration role:**

- Depends on Linux kernel APIs: CRC CCITT, module params, mutexes, SKB manipulation, `mac80211` types, LED class support, clock APIs, RCU, bit operations, sleeps/delays.
- Depends heavily on local rt2x00 infrastructure from `rt2x00.h`, `rt2800lib.h`, and `rt2800.h`: register definitions, bitfield helpers, EEPROM helpers, queue abstractions, descriptor helpers, chip/RF predicates, debugfs hooks, firmware write backend, and mac80211 glue.
- Exports many functions with `EXPORT_SYMBOL_GPL`, indicating this library is shared by bus-specific RT2800 implementations such as PCI/USB/SoC drivers.
- The file acts as the hardware-policy layer: bus-specific code supplies register access and firmware write hooks, while this file programs common RT2800 MAC/BBP/RF behavior.

**Risks and sharp edges:**

- Register access is timing-sensitive. Many paths rely on busy-bit polling, fixed delays, and magic constants; incorrect ordering can hang hardware or corrupt RF state.
- EEPROM mapping is chipset-dependent. Accessing unmapped logical EEPROM words only warns and returns index `0`, which can accidentally alias `EEPROM_CHIP_ID` if callers misuse unsupported words.
- Firmware validation assumes `len >= 2` inside CRC logic; callers currently validate length shape before chunked CRC, but direct misuse of `rt2800_check_firmware_crc()` would be unsafe.
- TX status matching is fragile: `rt2800_txdone_entry_check()` matches WCID/ACK/PID and treats aggregate status specially. Mismatches fall back to no-match handling and can degrade retry/rate-control accounting.
- Beacon writes temporarily disable beacon generation and mutate/free the entry SKB. Error paths set `entry->skb = NULL`; callers must not reuse it afterward.
- TX power code mixes EEPROM calibration, regulatory/user limits, bandwidth compensation, temperature/TSSI compensation, and chip-specific register width constraints. Small arithmetic changes can affect compliance or radio performance.
- Several comments mark incomplete or questionable behavior: TX beamforming TODOs, RF/BBP overwrite FIXMEs, missing temperature compensation for some chips, unclear RF55xx behavior, and partially vendor-derived constants.
- This chunk ends mid-function in `rt2800_init_rfcsr_3883()`, so later initialization dispatch and file-level behavior are not visible here.

**Study notes:**

- Start with the access pattern: all BBP/RFCSR indirect operations serialize on `csr_mutex` and wait for hardware readiness before issuing CSR writes.
- EEPROM values drive most calibration: RSSI offsets, LNA gain, TX power by rate, TSSI bounds, antenna diversity, DAC/ADC path disabling, and IQ calibration.
- Chip handling is mostly explicit conditionals on `rt2x00dev->chip.rt` and `chip.rf`; understanding supported hardware requires tracing those switches.
- TX/RX descriptors are written/read through bitfield macros rather than structs, which is important for ABI/hardware layout stability.
- The driver distinguishes bus types (`rt2x00_is_usb/pci/pcie/soc`) in firmware size, MCU availability, timing registers, DMA setup, and antenna/frequency handling.

### Chunk 2: `chunk-c4f0d804b0cc-00002-of-00002`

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
