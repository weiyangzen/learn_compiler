## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/dm_common.c`
Purpose: shared dynamic-management logic for RTL8192D: thermal TX power tracking, false-alarm accounting, DIG/CCK packet-detect tuning, EDCA turbo, and RSSI-based state updates.

Important symbols/configuration: `ofdmswing_table`, `cckswing_table_*`, and thermal `index_mapping*` tables drive register-programmed power swing. Core flows are `rtl92d_dm_txpower_tracking_callback_thermalmeter()`, `rtl92d_dm_false_alarm_counter_statistics()`, `rtl92d_dm_dig()`, and `rtl92d_dm_check_edca_turbo()`. State is carried in `rtlpriv->dm`, `dm_digtable`, `falsealm_cnt`, `rtlphy->iqk_matrix`, and efuse calibration fields.

Dependencies/integration: heavily depends on BB/RF register helpers (`rtl_get_bbreg`, `rtl_set_bbreg`, `rtl_get_rfreg`, `rtl_set_rfreg`), PHY calibration callbacks in `rtlpriv->cfg->ops`, and locking helpers from `phy_common.h` for CCK/PageA access. `rtl8192de/dm.c` invokes these routines from its watchdog path.

Risks/study notes: behavior is table-driven and hardware-specific; most limits are implicit. `rtl92d_dm_rxgain_tracking_thermalmeter()` indexes `index_mapping` from a raw thermal delta without an explicit clamp. `cck_index` starts at `0` in the active adjustment path rather than from `cck_index_old`, so 2.4 GHz CCK adjustments are worth re-checking if behavior looks odd.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/dm_common.h`
Purpose: shared DM constants and public entry points for RTL8192D-family drivers.

Important symbols/configuration: defines DIG thresholds (`DM_DIG_FA_*`), TX high-power levels, table sizes, rate-adaptation states, and thermal mapping sizes (`INDEX_MAPPING_NUM`). Public API exposes txpower tracking, false-alarm stats, DIG, EDCA turbo, and RA-mask init.

Dependencies/integration: included by both common RTL8192D code and the `rtl8192de` PCI variant. Constants here are consumed directly by `dm_common.c` and `rtl8192de/dm.c`.

Risks/study notes: this header is a policy surface: changing thresholds here changes watchdog/runtime behavior globally. Names are hardware/firmware-tuned rather than self-describing.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/fw_common.c`
Purpose: shared firmware transport/control helpers: enable download mode, write paged firmware, wait for checksum/ready state, reset 8051, poll FW init, and send H2C commands.

Important symbols/configuration: `rtl92d_enable_fw_download()`, `rtl92d_write_fw()`, `rtl92d_fw_free_to_go()`, `rtl92d_firmware_selfreset()`, `rtl92d_fw_init()`, and `rtl92d_fill_h2c_cmd()`. H2C uses four hardware mailboxes plus optional extension bytes; synchronization is via `rtlhal->h2c_setinprogress` and `rtlpriv->locks.h2c_lock`.

Dependencies/integration: depends on register definitions in `reg.h`, firmware layout macros in `fw_common.h`, transport helpers like `rtl_fw_page_write`, and power-state checks from `rtl_ps_ctl`. `rtl8192de/fw.c` builds its download flow on top of these primitives.

Risks/study notes: H2C path busy-waits with `udelay()` and hand-rolled retry counters, so misuse in atomic/latency-sensitive paths matters. The command encoder only handles payload lengths `1...5`; larger lengths silently fall into an error path.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/fw_common.h`
Purpose: shared firmware constants, header parsing helpers, and H2C payload layout for RTL8192D.

Important symbols/configuration: download address/page sizing macros, `IS_FW_HEADER_EXIST()`, firmware header field extractors, bit masks for RAID/rate-mask/short-GI/MACID packing, and `struct rtl92d_rate_mask_h2c`.

Dependencies/integration: used by both common firmware helpers and PCI-specific firmware download/rate-mask code. The packed H2C struct is the ABI boundary between driver and device firmware.

Risks/study notes: firmware-header detection accepts multiple signatures, which matters when tracing variant support. The bitfield-packing macros define an on-wire format; changing them is firmware-ABI sensitive.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/hw_common.c`
Purpose: shared hardware-control helpers spanning beacon control, generic get/set HW vars, LLT programming, security enablement, EEPROM/efuse parsing, rate-table/rate-mask programming, GPIO radio switch handling, and CAM key installation.

Important symbols/configuration: `rtl92d_get_hw_reg()` / `rtl92d_set_hw_reg()` are the central variable switchboards. EEPROM parsing lives in `_rtl92d_readpowervalue_fromprom()`, `_rtl92d_read_txpower_info()`, `_rtl92d_read_adapter_info()`, and `rtl92d_read_eeprom_info()`. Rate adaptation splits between direct ARFR programming (`rtl92d_update_hal_rate_table`) and firmware H2C mask updates (`rtl92d_update_hal_rate_mask`).

Dependencies/integration: depends on CAM helpers, efuse access, PHY helpers from `phy_common.c`, firmware H2C helpers, and common register constants. The PCI variant overrides some HW vars in `rtl8192de/hw.c` but falls back here for most behavior.

Risks/study notes: efuse parsing is dense and offset-heavy; channel/group indexing is easy to get wrong. `_rtl92d_read_macphymode_from_prom()` and chip-cut detection materially change later PHY/band assumptions. `rtl92d_set_key()` mixes AP/station/group/pairwise paths and is a good place to trace security CAM behavior.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/hw_common.h`
Purpose: public declarations for shared RTL8192D hardware helpers.

Important symbols/configuration: exports beacon control, generic HW var accessors, LLT writer, EEPROM reader, rate-table updater, GPIO radio check, and key installation.

Dependencies/integration: included by `rtl8192de/hw.c` and other variant code to reuse common hardware routines.

Risks/study notes: this is the common HW surface; most variant drivers layer transport- or platform-specific behavior around these functions rather than replacing them.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/main.c`
Purpose: minimal module metadata for RTL8192D common routines.

Important symbols/configuration: only `MODULE_AUTHOR`, `MODULE_LICENSE`, and `MODULE_DESCRIPTION`.

Dependencies/integration: participates in kernel module identification only.

Risks/study notes: no runtime logic here.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/phy_common.c`
Purpose: shared PHY/RF plumbing: raw RF serial read/write, PHY register-definition setup, TX power selection, RF env control, calibration state save/restore, IQK bookkeeping, IO pause/resume hooks, and MAC/PHY mode configuration.

Important symbols/configuration: low-level accessors `_rtl92d_phy_rf_serial_read/_write`, exported `rtl92d_phy_query_rf_reg()` and `rtl92d_phy_set_rf_reg()`, channel lookup table `channel_all`, and mode/config helpers like `rtl92d_phy_config_macphymode_info()`. Calibration support includes IQK reset, ADDA/MAC save helpers, curve-index calculation, and scan-time IO commands.

Dependencies/integration: used by both common DM/rate/power code and the PCI variant PHY init path. Relies on `reg.h` register map, RF type/band enums, and external PHY init/calibration routines not shown here.

Risks/study notes: channel indexing is nontrivial because `channel_all` mixes 2.4 GHz and 5 GHz channels; several helpers use “place” indexes rather than channel numbers. `rtl92d_get_chnlgroup_fromarray()` expects an index into `channel_all`, not a raw channel number.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/phy_common.h`
Purpose: shared PHY constants, locking helpers, and exported PHY function declarations.

Important symbols/configuration: IQK/calibration constants, `RX_INDEX_MAPPING_NUM`, inline lock helpers for shared CCK/PageA access and PCI RF serialization, and APIs for RF register access, TX power programming, IQK reset, IO pause/resume, and MAC/PHY mode config.

Dependencies/integration: included by DM, RF, and PCI-variant code. The lock helpers gate behavior by interface type and interface index.

Risks/study notes: the comments explicitly note sparse/context-balance concerns, which explains why inline helpers are also redeclared. Locking behavior differs between USB and PCI paths.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/reg.h`
Purpose: master register/bitfield/EEPROM map for RTL8192D.

Important symbols/configuration: defines IO-space register addresses, BB/RF page offsets, descriptor-related rate masks, CAM/security bits, firmware download bits, EEPROM offsets/defaults, LLT helpers, and many MAC/PHY control bit masks.

Dependencies/integration: nearly every source file here consumes this header; it is the hardware ABI map for register access.

Risks/study notes: this is the most important reference for correlating magic numbers in the C files. There are a few compatibility aliases and mixed naming styles from earlier chips, so always confirm the exact register family before reuse.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/rf_common.c`
Purpose: shared RF6052-specific bandwidth and transmit-power programming.

Important symbols/configuration: `rtl92d_phy_rf6052_set_bandwidth()`, `rtl92d_phy_rf6052_set_cck_txpower()`, and `rtl92d_phy_rf6052_set_ofdm_txpower()`. OFDM power programming is built from `_rtl92d_phy_get_power_base()`, regulatory-mode selection in `_rtl92d_get_txpower_writeval_by_regulatory()`, and register writes via `_rtl92d_write_ofdm_power_reg()`.

Dependencies/integration: consumes efuse TX power tables populated by `hw_common.c`, per-rate offsets captured in `rtlphy->mcs_offset`, and low-level BB/RF accessors from `phy_common.c`.

Risks/study notes: regulatory mode `0..3` substantially changes power derivation logic. The code clamps per-byte TX power late, after aggregating base plus offset, which is easy to miss when tracing effective power.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/rf_common.h`
Purpose: public RF6052 helper declarations.

Important symbols/configuration: exports bandwidth, CCK TX power, and OFDM TX power setters.

Dependencies/integration: used by shared PHY code and the PCI variant.

Risks/study notes: small header, but these functions are central to channel/bandwidth/power transitions.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/trx_common.c`
Purpose: shared RX descriptor parsing, PHY-status interpretation, smoothed RSSI/EVM tracking, and minimal generic descriptor set/get helpers.

Important symbols/configuration: `_rtl92d_query_rxphystatus()` converts PHY status into `rtl_stats`; `_rtl92d_translate_rx_signal_stuff()` correlates descriptors with 802.11 headers to decide BSSID/self/beacon relevance; `rtl92d_rx_query_desc()` fills `ieee80211_rx_status`. Descriptor mutation/inspection is centralized in `rtl92d_set_desc()` and `rtl92d_get_desc()`.

Dependencies/integration: depends on descriptor bit helpers from `trx_common.h`, stats smoothing state in `rtlpriv->stats`, and rate/signal helper functions from the broader rtlwifi core. This is the common RX/TX descriptor bridge reused by transport-specific code.

Risks/study notes: signal-strength computation differs sharply between CCK and OFDM/HT packets. `rx_status->signal` is derived from `recvsignalpower + 10`, so users comparing it with `signalstrength`/`rx_pwdb_all` need to distinguish raw dBm-like and scaled values.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/trx_common.h`
Purpose: descriptor-field accessor library plus shared RX FW-info struct definition.

Important symbols/configuration: a large set of inline setters/getters for TX/RX descriptor fields, early-mode metadata writers, `enum rtl92d_rx_desc_enc`, and packed `struct rx_fwinfo_92d`.

Dependencies/integration: consumed by common TRX code and likely transport-specific TX paths elsewhere. These helpers encode the descriptor ABI exactly via `le32p_replace_bits()` / `le32_get_bits()`.

Risks/study notes: this header is effectively a hardware ABI spec. The packed layout and bit assignments must stay aligned with DMA descriptor format.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/Makefile`
Purpose: builds the PCIe `rtl8192de` module from variant-specific objects.

Important symbols/configuration: object list is `dm.o fw.o hw.o led.o phy.o rf.o sw.o table.o trx.o`; final module is gated by `CONFIG_RTL8192DE`.

Dependencies/integration: shows the split between common RTL8192D code and the PCIe-specific layer in `rtl8192de/`.

Risks/study notes: useful as the variant boundary map; the shared `rtl8192d` files in this prompt supply common logic reused by these PCIe objects.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/dm.c`
Purpose: PCIe-variant DM wrapper that initializes common DM state and runs the watchdog policy for dynamic TX power, DIG, false-alarm handling, RSSI reporting, and EDCA turbo.

Important symbols/configuration: `rtl92de_dm_init()` selects `DM_TYPE_BYDRIVER`, seeds DIG bounds, and enables shared features. `rtl92de_dm_watchdog()` is the periodic orchestrator. Local-only logic is mainly `rtl92d_dm_dynamic_txpower()` and `rtl92d_dm_pwdb_monitor()`.

Dependencies/integration: calls many `rtl8192d/dm_common.c` routines and reuses shared constants from `dm_common.h`. H2C RSSI reporting depends on whether RA mask control is by driver or firmware.

Risks/study notes: several shared features are commented out in the watchdog, notably thermal tracking and rate-adaptive mask refresh. Dynamic TX power thresholds differ between 2.4 GHz and 5 GHz and hinge on smoothed PWDB values from RX processing.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/dm.h`
Purpose: public declarations for the PCIe variant’s DM init/watchdog entry points.

Important symbols/configuration: exports `rtl92de_dm_init()` and `rtl92de_dm_watchdog()`.

Dependencies/integration: included by `rtl8192de/hw.c` and likely other variant control paths.

Risks/study notes: include guard still says `RTL92C`, reflecting code lineage rather than function.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/fw.c`
Purpose: PCIe firmware download orchestration and reserved-page packet setup for firmware power-save/join operations.

Important symbols/configuration: `rtl92d_download_fw()` serializes multi-MAC firmware download with `globalmutex_for_fwdownload` and a shared in-progress bit at register `0x1f`. `_rtl92d_cmd_send_packet()` reuses the beacon queue for firmware command packets. `reserved_page_packet[]` contains canned beacon/PS-Poll/null/probe-response frames, and `rtl92d_set_fw_rsvdpagepkt()` patches addresses before sending them and notifying firmware via `H2C_RSVDPAGE`.

Dependencies/integration: builds on shared helpers from `fw_common.c` and uses PCI TX-ring details from `rtl_pci`. `rtl8192de/hw.c` triggers reserved-page programming during join-BSS report handling.

Risks/study notes: the reserved-page contents are literal frame images embedded in the driver; bugs here are hard to spot without frame-level inspection. Download coordination assumes the shared status bit and `REG_MCUFWDL` accurately reflect cross-MAC progress.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/fw.h`
Purpose: public declarations for PCIe firmware download and reserved-page setup.

Important symbols/configuration: exports `rtl92d_download_fw()` and `rtl92d_set_fw_rsvdpagepkt()`.

Dependencies/integration: used by `rtl8192de/hw.c`.

Risks/study notes: the function names stay `rtl92d_*` because they wrap shared 8192D firmware behavior for the `rtl8192de` transport.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/hw.c`
Purpose: main PCIe hardware bring-up/tear-down and runtime HW-control layer: DBI access, LLT setup, MAC init, firmware+PHY init sequencing, media-status changes, interrupt control, beacon setup, suspend/resume, and power-off.

Important symbols/configuration: `rtl92de_hw_init()` is the top-level initialization sequence; `_rtl92de_init_mac()` and `_rtl92de_hw_configure()` do most register programming; `_rtl92de_llt_table_init()` sets packet-buffer topology. Variant-specific `rtl92de_set_hw_reg()` overrides ACM, RCR, join-BSS report, TSF correction, interrupt migration, and TX interrupt gating. `rtl92de_card_disable()` and `_rtl92de_poweroff_adapter()` implement shutdown.

Dependencies/integration: layers on shared `rtl8192d` firmware, DM, PHY, RF, EEPROM, and key-management helpers. Owns PCI ring addresses and interrupt masks via `rtl_pci`, then delegates generic work to `hw_common.c`.

Risks/study notes: initialization order is strict: power-on, MAC, firmware, MAC/BB/RF config, security, txpower, DM, calibration. Many hardware magic values are written directly; tracing a runtime symptom usually requires pairing this file with `reg.h` and shared PHY helpers.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/hw.h`
Purpose: public declarations for PCIe variant hardware-control functions.

Important symbols/configuration: exports init/disable/interrupt/media/beacon/DBI/suspend-resume helpers and `rtl92d_linked_set_reg()`.

Dependencies/integration: used by the rest of the `rtl8192de` variant layer.

Risks/study notes: this is the transport-specific HW API, while common register-variable handling stays in `rtl8192d/hw_common.h`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/led.c`
Purpose: software LED control for the PCIe variant.

Important symbols/configuration: `rtl92de_sw_led_on()`, `rtl92de_sw_led_off()`, and `rtl92de_led_control()`. LED programming is register-driven via `REG_LEDCFG*`, with special handling for device IDs `0x8176` and `0x8193`, plus open-drain mode handling.

Dependencies/integration: called from hardware/media-status flows in `hw.c` through the driver’s `ops->led_control` hook.

Risks/study notes: `LED_PIN_LED1` on-path writes `REG_LEDCFG2` after reading `REG_LEDCFG1`, which is unusual enough to verify if debugging LED1 behavior. Most LED actions collapse to simple on/off rather than richer blink patterns.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/led.h`
Purpose: public declarations for PCIe LED helpers.

Important symbols/configuration: exports on/off/control functions.

Dependencies/integration: small transport-specific surface consumed by `hw.c` or ops tables.

Risks/study notes: include guard still references `RTL92CE`, another lineage artifact.
