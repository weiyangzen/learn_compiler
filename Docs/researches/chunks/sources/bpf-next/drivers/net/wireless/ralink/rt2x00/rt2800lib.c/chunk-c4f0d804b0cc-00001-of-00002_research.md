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
