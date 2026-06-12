# Chunk Research: chunk_21d1eb5676ee_0001

Source path: `sources/linux/drivers/net/wireless/ralink/rt2x00/rt2800lib.c`  
Line range: 1-8257

## Scope

This chunk covers the first major part of `rt2800lib.c`, the generic Ralink/MediaTek rt2800 support library shared by bus-specific rt2x00 drivers. It includes module setup, low-level BBP/RF/RFCSR/EEPROM access helpers, firmware loading, TX/RX descriptor processing, TX status handling, watchdogs, beacon programming, debugfs/LED hooks, encryption/WCID/STA configuration, BSS/channel/antenna/ERP configuration, TX power and gain calibration, link tuning, common MAC register initialization, BBP initialization, RX filter calibration, normal RF mode setup, and the beginning of chip-specific RFCSR initialization through an incomplete `rt2800_init_rfcsr_3883()` body at the chunk boundary.

## APIs And Entry Points

Exported APIs visible in this chunk:

- `rt2800_mcu_request()` sends firmware/MCU mailbox commands for non-SoC devices through `H2M_MAILBOX_CSR` and `HOST_CMD_CSR`.
- `rt2800_wait_csr_ready()`, `rt2800_wait_wpdma_ready()`, and `rt2800_disable_wpdma()` gate startup/shutdown around stable CSR and idle DMA state.
- `rt2800_get_txwi_rxwi_size()` selects TXWI/RXWI descriptor sizes by chipset.
- `rt2800_check_firmware()` validates firmware size/version shape and per-block CRC; `rt2800_load_firmware()` wakes/initializes hardware, writes firmware through the bus driver, waits for `PBF_SYS_CTRL_READY`, and sends the USB boot signal.
- `rt2800_write_tx_data()` fills the TXWI descriptor from `txentry_desc`; `rt2800_process_rxwi()` parses RXWI into `rxdone_entry_desc`, converts AGC RSSI, and strips RXWI from the skb.
- `rt2800_txdone_entry()`, `rt2800_txdone()`, `rt2800_txstatus_timeout()`, `rt2800_txstatus_pending()`, and `rt2800_txdone_nostatus()` reconcile hardware TX status FIFO entries with software queues.
- `rt2800_watchdog()` detects DMA-busy or queue-hang conditions and restarts mac80211 hardware when requested by the `watchdog` module parameter.
- `rt2800_write_beacon()` and `rt2800_clear_beacon()` write/clear beacon SRAM slots and maintain beacon offset registers.
- `rt2800_rt2x00debug` exposes CSR/EEPROM/BBP/RF/RFCSR debugfs access when `CONFIG_RT2X00_LIB_DEBUGFS` is enabled.
- `rt2800_rfkill_poll()` reads the hardware rfkill GPIO source.
- `rt2800_config_shared_key()`, `rt2800_config_pairwise_key()`, `rt2800_sta_add()`, `rt2800_sta_remove()`, and `rt2800_pre_reset_hw()` manage hardware WCID/key tables and station-to-WCID state.
- `rt2800_config_filter()`, `rt2800_config_intf()`, `rt2800_config_erp()`, `rt2800_config_ant()`, and `rt2800_config()` apply mac80211 filter, interface, ERP/HT, antenna, channel, power, retry, and power-save settings.
- `rt2800_gain_calibration()` recalculates TX power for the current channel; `rt2800_vco_calibration()` triggers periodic RF VCO calibration and restores TX PA pins.
- `rt2800_link_stats()`, `rt2800_reset_tuner()`, and `rt2800_link_tuner()` update link quality counters and dynamic VGC levels.

Important static/internal entry points:

- Register helpers: `rt2800_bbp_read/write()`, `rt2800_rfcsr_read/write()`, banked RFCSR helpers, BBP DCOC/GLRT helpers, legacy `rt2800_rf_write()`, and EEPROM map/read/write helpers.
- Channel programming fanout: `rt2800_config_channel()` dispatches to RF-specific implementations for RF2xxx, RF3xxx, RF3052, RF3053, RF3290, RF3322, RF3853, RF53xx, RF55xx, and RF7620.
- TX power programming fanout: `rt2800_config_txpower()` dispatches to RT3593/RT3883, RT6352, or legacy RT28xx algorithms.
- Initialization fanout: `rt2800_init_registers()` performs common MAC/PBF/protection/key/queue/timer setup; `rt2800_init_bbp()` dispatches to chip-specific BBP setup; RFCSR setup functions begin with `rt2800_init_rfcsr_305x_soc()` and continue through the partial `rt2800_init_rfcsr_3883()`.

## Control Flow

Early device bring-up in this chunk is staged around hardware readiness. Firmware validation happens before loading. `rt2800_load_firmware()` optionally enables WLAN for RT3290, disables autowakeup, waits for CSR readiness, handles PCI/PCIe power clock quirks, disables WPDMA, writes firmware through `rt2800_drv_write_firmware()`, waits for PBF readiness, disables DMA again, clears MCU/BBP mailbox registers, and sends a USB boot signal when needed.

Register access control is centralized through busy-bit wait loops. BBP and RFCSR accesses take `rt2x00dev->csr_mutex`, poll indirect access registers via `WAIT_FOR_BBP`, `WAIT_FOR_RFCSR`, `WAIT_FOR_RFCSR_MT7620`, `WAIT_FOR_RF`, and `WAIT_FOR_MCU`, then encode register number/data fields with `rt2x00_set_field*()`. RT6352/MT7620 RFCSR access uses alternate bitfields.

TX flow starts in `rt2800_write_tx_data()`, which writes TXWI words for PHY mode, MCS, AMPDU, ACK, WCID/key index, byte count, queue id, and packet id. Completion flow drains `rt2x00dev->txstatus_fifo` in `rt2800_txdone()`, maps status queue id to a TX queue, checks the done entry, validates WCID/ACK/PID against the original TXWI, and calls either matched `rt2x00lib_txdone()` or nomatch `rt2x00lib_txdone_nomatch()` with fallback/retry metadata. Timeout and no-status handling provide failure completion for IO-failed or stale pending entries.

RX flow in this chunk is descriptor-only. `rt2800_process_rxwi()` reads RXWI fields, sets cipher, size, MCS/rate mode, HT flags, bandwidth, RSSI via EEPROM-calibrated AGC conversion, and removes RXWI bytes from the skb. Actual DMA receive refill/interrupt code is outside this chunk and likely bus-specific.

Configuration flow routes from `rt2800_config()`: LNA gain is recalculated first, channel changes snapshot survey counters before calling `rt2800_config_channel()` and TX power programming, power-only changes re-run TX power, retry-limit changes update `TX_RTY_CFG`, and power-save changes program `AUTOWAKEUP_CFG` and call the library `set_device_state` operation. Channel configuration is the densest path: it clamps EEPROM channel powers, dispatches by RF chipset to PLL/RFCSR programming, then applies shared BBP bandwidth, HT40 polarity, LNA/PA pin, GPIO, AGC, IQ calibration, and statistics reset steps.

Initialization flow in `rt2800_init_registers()` first disables DMA and calls a bus/device hook `rt2800_drv_init_registers()`, then writes common MAC defaults. It has long chipset-specific branches for TX switch settings, coexistence, ALC, TXBF, AMPDU length, protection registers, USB DMA options, retry/fallback tables, WCID/key cleanup, beacon slot cleanup, clock-cycle calibration, and channel statistics timer setup. BBP initialization then dispatches by `chip.rt`, writes defaults, and for most chips overlays EEPROM BBP entries after chip defaults. RFCSR initialization functions follow the same pattern: write fixed RFCSR defaults, run calibration, apply LED open-drain and normal-mode setup, and preserve calibration results in `rt2800_drv_data`.

## State And Data

Key device state touched in this chunk:

- `rt2x00dev->csr_mutex` serializes indirect BBP/RF/RFCSR/MCU transactions.
- `rt2x00dev->chip.rt` and `rt2x00dev->chip.rf` drive nearly all chipset/RF conditional behavior.
- `rt2x00dev->default_ant`, `curr_band`, `rf_channel`, `lna_gain`, `freq_offset`, `tx_power`, `long_retry`, and device flags influence channel, RSSI, power, and TX status behavior.
- `rt2x00dev->txstatus_fifo`, queue flags, queue watchdog fields, and queue indices model TX completion and hung queue detection.
- `rt2x00dev->chan_survey[]` accumulates hardware idle/busy counters before channel switching and during watchdog checks.
- `rt2800_drv_data` stores per-driver mutable calibration and station state: `calibration_bw20`, `calibration_bw40`, `bbp25`, `bbp26`, `txmixer_gain_24g`, `txmixer_gain_5g`, `sta_ids`, `wcid_to_sta`, `ampdu_factor_cnt`, and `max_psdu`.
- EEPROM maps `rt2800_eeprom_map` and `rt2800_eeprom_map_ext` abstract different EEPROM layouts for regular vs RT3593/RT3883 devices.
- Hardware tables programmed here include shared/pairwise key memory, WCID attributes, IV/EIV entries, shared key mode registers, beacon SRAM, TX power registers, fallback tables, protection registers, and BBP/RFCSR banks.

The module-level `modparam_watchdog` defaults to `RT2800_WATCHDOG_DMA_BUSY` and controls which watchdog mechanisms are enabled once copied into link state elsewhere.

## Dependencies

This chunk depends heavily on the rt2x00 core and local headers:

- `rt2x00.h`, `rt2800lib.h`, and `rt2800.h` provide device structs, queue helpers, register addresses, field definitions, chip/RF predicates, EEPROM constants, TXWI/RXWI layouts, and exported prototypes.
- Bus-specific hooks/macros such as `rt2800_register_read/write`, `rt2800_register_write_lock`, `rt2800_register_multiwrite`, `rt2800_drv_write_firmware`, `rt2800_drv_get_txwi`, `rt2800_drv_get_dma_done`, and `rt2800_drv_init_registers` are declared elsewhere and implemented by PCI/USB/SOC glue.
- mac80211/cfg80211 types and callbacks provide `ieee80211_hw`, `ieee80211_vif`, `ieee80211_sta`, `ieee80211_conf`, `ieee80211_channel`, BSS changed flags, channel definitions, TX status structures, and restart/survey expectations.
- Linux kernel helpers include CRC-CCITT, skb manipulation, kfifo, bitops, RCU, mutexes, clocks, module parameters, nvmem-adjacent headers, sleeping/delay primitives, LEDs, and debugfs support.
- Hardware/firmware dependencies include the rt2800 MCU mailbox protocol, firmware block size/CRC format, EEPROM calibration fields, and undocumented vendor-derived register constants.

## Risks And Edge Cases

- Indirect BBP/RF/RFCSR accesses rely on busy bits clearing within fixed retry counts. Failed waits can return all-ones values that propagate as `0xff` register data; callers often proceed without local error handling.
- Many chipset branches write magic register values from vendor behavior. Several comments mark unresolved or suspicious behavior (`TODO`, `FIXME`, "overwrite", unknown TXBF, missing RX IQ calibration, incomplete RF filter calibration), so regressions can be hardware-specific and hard to validate without the affected chip.
- `rt2800_config_channel_rf53xx()` indexes 14-entry per-channel arrays with `rf->channel - 1`; it assumes 2.4 GHz channel numbers 1-14 for those paths. Invalid channel data would produce out-of-bounds access.
- TX status matching can fall back to nomatch handling for aggregate cases or missing entries. The code explicitly notes that unmatched entries may report no retries, which can mislead rate control.
- `rt2800_write_beacon()` mutates and frees `entry->skb`; padding failure leaves `entry->skb = NULL` after `skb_pad()` frees it. Callers must treat beacon skb ownership as consumed.
- Watchdog reset is skipped while scanning, but DMA-busy/hung counters are otherwise persistent across ticks and can trigger `ieee80211_restart_hw()`. False positives depend on queue progress and coherent interrupt bits.
- Power calibration combines EEPROM by-rate values, TSSI boundaries, regulatory limits, HT40 compensation, and per-chip clamps. There are signed/unsigned conversions and known vendor quirks, especially RT6352 replacing value `0x20` with `0x21`.
- `rt2800_vco_calibration()` disables PA pins before calibration and restores only selected chain/band pins afterward. Unsupported RF chips hit `WARN_ONCE()` and return before restoring after the initial TX pin disable only if they reach the default case after disabling, which is a notable failure risk for new RF IDs.
- Initialization clears large hardware tables: 256 WCIDs, 256 IV/EIV entries on non-reset starts, and 8 beacon slots. Reset paths intentionally preserve IVs, so reset vs cold-start flag correctness matters for encrypted connections.
- Clock-cycle setup for SoC falls back to rate `125` if bus/cpu clocks are unavailable; wrong clock assumptions can affect timing registers.
- This chunk ends mid-function in `rt2800_init_rfcsr_3883()`, so any finalization, normal-mode setup, or calls after line 8257 are not visible here.

## Unresolved Cross-Chunk References

- The rest of `rt2800_init_rfcsr_3883()` starts in this chunk but continues after line 8257. Any concluding BBP writes, frequency calibration, normal-mode setup, or return path for RT3883 RFCSR initialization must be verified in the next chunk.
- Later RFCSR initialization functions listed by the full symbol table but not in this range include RT5390, RT5392, RT5592, RT6352 and deeper RT6352 calibration helpers. The top-level `rt2800_init_rfcsr()` dispatcher is also outside this chunk.
- Radio enable/disable, EEPROM/efuse/nvmem loading, EEPROM validation/probing, hardware mode probing, key sequence retrieval, RTS threshold, TX queue config, TSF, AMPDU action, and survey callbacks are all outside this chunk and must be integrated with the exported/config paths summarized here.
- Bus-specific register operations and DMA/FW hooks are external to this file or outside this chunk, so this report infers their role from call sites only.
- Several state fields used here are initialized later or elsewhere: `drv_data->txmixer_gain_*`, `rt2x00dev->freq_offset`, `link.watchdog`, hardware capability flags, antenna defaults, `curr_band`, and station private WCID state.

## Chunk-Level Summary

Lines 1-8257 implement most of the operational core for rt2800 devices: safe indirect register access, firmware loading, descriptor handling, status reconciliation, runtime configuration, calibration, and common initialization. The code is highly stateful and hardware-driven, with large switch trees over RT/RF chip IDs and many register sequences derived from vendor behavior. The dominant maintenance risk is that small ordering or bitfield changes can affect only specific chip revisions, bands, antenna configurations, or bus types, while visible error propagation is limited for most BBP/RFCSR programming paths.
