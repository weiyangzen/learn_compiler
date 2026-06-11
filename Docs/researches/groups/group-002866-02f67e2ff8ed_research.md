## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/trx.c`
- Purpose: PCIe-side RX/TX descriptor handling for RTL8192CE, including PHY-status decoding, RX status translation into `ieee80211_rx_status`, TX descriptor population, generic descriptor accessors, and TX polling.
- Important symbols: `_rtl92ce_query_rxphystatus()` computes RSSI/EVM/CCK signal quality; `rtl92ce_rx_query_desc()` parses RX descriptors and fixes `RX_FLAG_DECRYPTED` semantics for protected robust management frames; `rtl92ce_tx_fill_desc()` maps `rtl_tcb_desc` and station state into hardware TX fields; `rtl92ce_set_desc()/rtl92ce_get_desc()` are the generic descriptor field interface.
- Dependencies: pulls shared rtlwifi helpers from `wifi.h/base.h/stats.h`, PCIe support from `pci.h`, register/descriptor bit helpers from local `reg.h/def.h/phy.h/trx.h`, and mac80211 frame helpers throughout.
- Integration role: this is the concrete CE transport layer wired to the rest of rtlwifi; RX path feeds signal metadata into `rtl_process_phyinfo()`, while TX path bridges mac80211 TX info, per-station bandwidth/AMPDU state, crypto key type, and DMA mapping into hardware-owned descriptors.
- Risks: many hardware-tuned constants and signal-strength remaps are opaque; DMA mapping error just returns with no cleanup path here; `rtl92ce_is_tx_desc_closed()` ignores its `index` parameter and inspects `ring->idx`, which is surprising and worth checking against callers; several descriptor fields are only written on first segment, so fragment handling correctness depends on outside invariants.
- Study notes: compare this file with `rtl8192cu/trx.c` to separate transport-specific logic from shared 8192C MAC/PHY handling; the robust-mgmt decrypt fix is a notable mac80211 contract edge case.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/trx.h`
- Purpose: descriptor ABI header for RTL8192CE PCIe TX/RX rings.
- Important symbols: descriptor sizes (`TX_DESC_SIZE`, `RX_DESC_SIZE`, `USB_HWDESC_HEADER_LEN` despite PCIe usage), inline bitfield accessors for TX/RX descriptors, packed layout structs `tx_desc_92c`, `rx_desc_92c`, `rx_fwinfo_92c`, and exported CE TRX entry points.
- Dependencies: relies on kernel endian/bitfield helpers like `le32p_replace_bits()` and `le32_get_bits()`, plus shared rtlwifi types such as `rtl_tcb_desc` and `rtl_stats`.
- Integration role: establishes the binary contract between driver code and device DMA descriptors; all CE TRX code writes through these helpers instead of open-coded shifts.
- Risks: duplicated packed C bitfield structs plus inline mask accessors create two representations of the same hardware format; comments/constant names are somewhat transport-mixed (`USB_HWDESC_HEADER_LEN`), which can mislead maintenance.
- Study notes: the inline helpers are the authoritative write/read interface used by `trx.c`; the packed structs are useful as documentation, but the driver mostly manipulates raw `__le32 *`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/Makefile`
- Purpose: Kbuild aggregation for the RTL8192CU USB driver objects.
- Important symbols: `rtl8192cu-objs` lists `dm/hw/led/mac/phy/rf/sw/table/trx`; `obj-$(CONFIG_RTL8192CU)` produces `rtl8192cu.o`.
- Dependencies: purely build-system level, driven by `CONFIG_RTL8192CU`.
- Integration role: defines the compilation unit boundary for the USB variant.
- Risks: none in logic, but it shows `table.o` is linked directly, so large register tables are part of the module image.
- Study notes: useful map of the CU-specific source surface.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/def.h`
- Purpose: CU-specific chip-version additions layered on top of `rtl8192ce/def.h`.
- Important symbols: `NORMAL_CHIP`, `CHIP_VENDOR_UMC`, `CHIP_VENDOR_UMC_B_CUT`, `IS_92C_1T2R()`, `IS_VENDOR_UMC()`, and bonding helpers.
- Dependencies: directly includes CE `def.h`, so CU inherits most 8192C definitions rather than redefining them.
- Integration role: provides CU-specific chip-version decoding used in `mac.c`, `hw.c`, and firmware/table selection paths.
- Risks: macro layering across CE/CU headers makes it easy to lose track of which variant owns a flag; version decoding is heavily bit-encoded and fragile to bad assumptions.
- Study notes: read this together with `rtl92c_read_chip_version()` in `mac.c` and firmware/table selection in `sw.c`/`hw.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/dm.c`
- Purpose: dynamic-management hook for TX power reduction based on received signal strength.
- Important symbols: `rtl92cu_dm_dynamic_txpower()` reads link state and undecorated smoothed PWDB, picks `TXHIGHPWRLEVEL_*`, calls `rtl92c_phy_set_txpower_level()`, then uses `dm_restorepowerindex()` / `dm_writepowerindex()` to apply overrides.
- Dependencies: shared rtlwifi DM state in `rtl_priv->dm`, MAC state from `rtl_mac`, channel state from `rtl_phy`, and power-write helpers declared in `dm.h`.
- Integration role: runtime power-control policy for CU, likely called from the DM watchdog via the HAL ops table in `sw.c`.
- Risks: threshold logic is asymmetric and stateful; `LEVEL2` handling exists in the writeback path but is never selected in this function; correctness depends on external maintenance of `undec_sm_pwdb` / `entry_min_undec_sm_pwdb`.
- Study notes: compare with RF power write paths in `rf.c`, which also honor `dynamic_txhighpower_lvl`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/dm.h`
- Purpose: CU DM declarations layered on top of CE DM definitions.
- Important symbols: export of `rtl92cu_dm_dynamic_txpower()` plus power-index save/write/restore helpers.
- Dependencies: includes `../rtl8192ce/dm.h`.
- Integration role: thin interface between CU runtime DM policy and lower-level TX power programming.
- Risks: implementation of `dm_savepowerindex()/dm_writepowerindex()/dm_restorepowerindex()` is not visible here, so their side effects must be traced elsewhere.
- Study notes: this header is mostly a bridge, not a policy definition.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/hw.c`
- Purpose: core CU hardware bring-up, EEPROM parsing, queue/page allocation, security config, media-status handling, register get/set dispatch, rate-mask programming, beacon control, and radio GPIO checks.
- Important symbols: `_rtl92cu_phy_param_tab_init()` selects MAC/BB/RF tables by board type and RF count; `_rtl92cu_read_txpower_info_from_hwpg()` expands EEPROM groups into per-channel power arrays; `_rtl92cu_init_mac()` sequences power-on, LLT, queues, interrupts, EDCA, bandwidth, beacons; `rtl92cu_hw_init()` is full hardware init; `rtl92cu_set_hw_reg()/get_hw_reg()` implement the HAL register API; `rtl92cu_update_hal_rate_mask()` builds 5-byte H2C rate masks; `usb_cmd_send_packet()` is currently a stub that only frees the skb.
- Dependencies: broadest CU dependency hub, using efuse, CAM, power-save, USB transport, shared 8192C PHY/DM/FW helpers, local tables, and local TRX/LED/HW definitions.
- Integration role: central CU hardware backend invoked through `rtl_hal_ops` in `sw.c`; it ties EEPROM contents, USB endpoint setup, MAC/BB/RF init, firmware H2C messaging, and mac80211 state transitions together.
- Risks: many magic register values and long imperative power/reset sequences; `usb_cmd_send_packet()` is explicitly incomplete in comments, so H2C reserved-page behavior may be degraded; `rtl92cu_gpio_radio_on_off_checking()` mixes USB code with PCI-style power-state flags and has complex lock/state flow; some functions are empty (`rtl92cu_update_interrupt_mask()`).
- Study notes: this file is the best entry point for CU lifecycle understanding; follow from `rtl92cu_hw_init()` outward, then inspect `set_hw_reg()` cases that are actually used by higher layers.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/hw.h`
- Purpose: CU hardware constants and public hardware-operation prototypes.
- Important symbols: page-budget constants (`TX_TOTAL_PAGE_NUMBER`, `CHIP_*_PAGE_NUM_*`), board-type enums/macros, `RTL92C_DRIVER_INFO_SIZE`, and exported init/control functions.
- Dependencies: local register values/macros referenced from `hw.c`; shared rtlwifi types.
- Integration role: public interface for the CU hardware backend.
- Risks: many page-allocation constants are board/chip-cut specific and easy to misuse; `IS_HIGHT_PA` is misspelled and repeated through the codebase.
- Study notes: the page constants line up with `_rtl92cu_init_queue_reserved_page()` logic in `hw.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/led.c`
- Purpose: low-level software LED register toggling for CU.
- Important symbols: `rtl92cu_sw_led_on()`, `rtl92cu_sw_led_off()`, and `rtl92cu_led_control()`.
- Dependencies: uses `REG_LEDCFG2`, rtlwifi debug/logging, USB/PS state for suppression checks.
- Integration role: hardware LED backend referenced by HAL ops and by media/power transitions in `hw.c`.
- Risks: `rtl92cu_led_control()` currently only suppresses some actions and logs; it does not actually implement action-to-blink/state policy here.
- Study notes: the meaningful hardware writes are only in `sw_led_on/off`; higher-level LED behavior is minimal in this visible subset.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/led.h`
- Purpose: LED control declarations.
- Important symbols: prototypes for `rtl92cu_sw_led_on/off` and `rtl92cu_led_control`.
- Dependencies: shared rtlwifi LED enums.
- Integration role: small interface header for CU LED support.
- Risks: none beyond the implementation limitations in `led.c`.
- Study notes: use with `hw.c` media-status code, which calls `.led_control`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/mac.c`
- Purpose: shared 8192C MAC-side helpers reused by CU, including chip-version detection, LLT setup, CAM key programming, interrupt control, EDCA/retry/AMPDU defaults, network mode setup, and RX PHY signal interpretation.
- Important symbols: `rtl92c_read_chip_version()` decodes hardware version and RF topology; `rtl92c_init_llt_table()` programs transmit buffer linkage; `rtl92c_set_key()` maps rtlwifi security state into CAM entries; `rtl92c_init_*` functions write MAC defaults; `_rtl92c_query_rxphystatus()` and `rtl92c_translate_rx_signal_stuff()` compute signal metrics for RX frames.
- Dependencies: shared rtlwifi core/mac/phy/ps/cam/stats helpers, plus CU/CE local headers for regs/defs/trx.
- Integration role: this is the protocol/MAC common layer below CU-specific USB transport; `sw.c` wires many of these functions directly into the CU HAL ops table.
- Risks: mixed CE/CU reuse can obscure transport boundaries; CAM key setup has multiple special cases for AP/mesh/default keys; RX signal code duplicates logic also present in CE `trx.c`, which raises divergence risk.
- Study notes: despite living under `rtl8192cu/`, much of this file is 8192C-common behavior; compare the RX signal functions with `rtl8192ce/trx.c` for variant differences.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/mac.h`
- Purpose: public declarations for the shared 8192C MAC helper layer used by CU.
- Important symbols: LLT helpers, key/interrupt/QoS/init routines, RX descriptor/firmware structs, and `rtl92c_translate_rx_signal_stuff()`.
- Dependencies: shared kernel and rtlwifi types; local enum `rtl_desc_qsel` is declared elsewhere.
- Integration role: interface consumed by `hw.c`, `trx.c`, and `sw.c`.
- Risks: duplicates descriptor/fwinfo struct layouts that also exist in other headers, so ABI drift is possible.
- Study notes: use this header to identify which `mac.c` functions are expected to be variant-shared.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/phy.c`
- Purpose: CU PHY/RF register access backend, MAC/BB/RF table loading, bandwidth switching, BB enable, LC calibration, and RF power-state transitions.
- Important symbols: `rtl92cu_phy_query_rf_reg()/set_rf_reg()` abstract serial RF access; `rtl92cu_phy_bb_config()` and `_rtl92cu_phy_config_*_with_headerfile()` load table-driven MAC/BB/PG config; `rtl92cu_phy_set_bw_mode_callback()` applies 20/40 MHz changes to MAC/BB/RF; `_rtl92cu_phy_lc_calibrate()` performs LC calibration; `rtl92cu_phy_set_rf_power_state()` handles ERFON/ERFOFF/ERFSLEEP transitions.
- Dependencies: shared rtlwifi PHY machinery from `phy_common.h`, DM/FW helpers, local `table.h` register arrays, and CE PHY definitions included through `phy.h`.
- Integration role: hardware-programming backend behind HAL ops in `sw.c`; called during init, channel changes, bandwidth changes, and power transitions.
- Risks: extensive register magic and silent table-driven behavior; `_rtl92cu_phy_set_rf_power_state()` references PCI ring structures (`rtl_pci_priv`, `rtl8192_tx_ring`) even though CU is USB-facing, suggesting shared code reuse with potential conceptual mismatch.
- Study notes: table-driven loaders are the main path; the explicit code mostly sequences when those tables apply and how dynamic state changes are committed.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/phy.h`
- Purpose: CU PHY declarations layered atop CE PHY definitions.
- Important symbols: prototypes for BB block enable, config loaders, RF register access, LC calibration, bandwidth callback, and RF power-state changes.
- Dependencies: includes `../rtl8192ce/phy.h`.
- Integration role: CU-facing PHY interface used by `hw.c`, `rf.c`, and HAL registration.
- Risks: reused CE include means constants and helper contracts are inherited rather than localized.
- Study notes: pair with `phy.c` and `table.h`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/reg.h`
- Purpose: CU register namespace forwarding header.
- Important symbols: none locally; simply includes `../rtl8192ce/reg.h`.
- Dependencies: full register map comes from CE definitions.
- Integration role: confirms CU and CE share the same register definitions in this codebase.
- Risks: CU-specific register differences would be easy to miss because they are not isolated here.
- Study notes: if a register symbol is used in CU code, its actual definition lives in the CE header.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/rf.c`
- Purpose: CU RF6052 programming for bandwidth and transmit power, plus RF table loading.
- Important symbols: `rtl92cu_phy_rf6052_set_bandwidth()`, `rtl92cu_phy_rf6052_set_cck_txpower()`, `rtl92c_phy_get_power_base()`, `_rtl92c_get_txpower_writeval_by_regulatory()`, `_rtl92c_write_ofdm_power_reg()`, `rtl92cu_phy_rf6052_set_ofdm_txpower()`, and `rtl92cu_phy_rf6052_config()`.
- Dependencies: shared rtlwifi PHY state, EFUSE power tables, DM dynamic-power level, and table-loaded RF register arrays.
- Integration role: converts EEPROM/regulatory/channel/bandwidth/dynamic-TX-power state into concrete BB/RF TX gain registers.
- Risks: dense power arithmetic with many policy branches (`eeprom_regulatory` 0..3); values are saturated bytewise after composition, which is correct-looking but easy to break; high-power overrides in DM layer can bypass normal regulatory math.
- Study notes: this file is the main consumer of EEPROM power arrays built in `hw.c` and PG tables stored in `rtl_phy->mcs_offset`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/rf.h`
- Purpose: RF6052 CU declarations and constants.
- Important symbols: `RF6052_MAX_TX_PWR`, `RF6052_MAX_PATH`, and prototypes for RF config and TX power programming.
- Dependencies: shared rtlwifi radio-path types.
- Integration role: small interface layer between HAL ops / PHY code and RF programming code.
- Risks: duplicate prototype pairs for CCK/OFDM TX power functions appear in the header.
- Study notes: the duplication is harmless to compile but signals header cleanup debt.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/sw.c`
- Purpose: module glue for the RTL8192CU USB driver: firmware selection/loading, HAL ops table, USB interface config, module parameters, device ID table, and USB driver registration.
- Important symbols: `rtl92cu_init_sw_vars()` allocates firmware buffer and chooses firmware by chip cut; `rtl8192cu_hal_ops` wires the CU implementation surface; `rtl92cu_hal_cfg` declares register-map indirections and USB interface behavior; `rtl8192c_usb_ids[]` is the supported device list; `rtl8192cu_probe()` delegates to `rtl_usb_probe()`.
- Dependencies: everything converges here: shared rtlwifi core/USB/fw paths and all CU subsystems (`hw/mac/phy/rf/trx/dm/led`).
- Integration role: top-level module entrypoint and the single place that binds subsystem functions into the rtlwifi framework.
- Risks: firmware selection depends on `rtlhal.version`, so ordering with chip-version detection matters; large static USB ID table is maintenance-heavy; module parameters expose debug and software crypto toggles directly.
- Study notes: when tracing control flow, this file tells you which functions are actually live via HAL callbacks.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/table.c`
- Purpose: compiled-in register/value tables for CU MAC/BB/AGC/RF initialization and per-board power-group data.
- Important symbols: arrays such as `RTL8192CUPHY_REG_2TARRAY`, `RTL8192CUPHY_REG_1TARRAY`, `RTL8192CUPHY_REG_ARRAY_PG`, `RTL8192CURADIOA_2TARRAY`, `RTL8192CUMAC_2T_ARRAY`, AGC tables, and high-power (`*_HPARRAY`) variants.
- Dependencies: consumed by `hw.c` table selection and `phy.c`/`rf.c` loaders.
- Integration role: this is effectively firmware-like static configuration data shipped inside the module for multiple hardware cuts and board variants.
- Risks: opaque magic values dominate; correctness depends entirely on matching the right array to chip version/board type; there is no self-description beyond symbol names and array lengths.
- Study notes: treat this as hardware data, not logic; the interesting part is which loader uses which array and under what conditions.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/table.h`
- Purpose: declarations and lengths for the CU static configuration tables.
- Important symbols: length macros for each table family and `extern` declarations for all arrays, including HP variants.
- Dependencies: used by `hw.c` and `phy.c`.
- Integration role: typed index of the register-table inventory.
- Risks: length constants must stay exactly aligned with the data definitions or table walkers will misstep.
- Study notes: useful for understanding which variant dimensions exist: 1T vs 2T, normal vs high-power, MAC vs PHY vs radio vs AGC, and PG overlays.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/trx.c`
- Purpose: CU USB transport RX/TX implementation: endpoint discovery/mapping, RX descriptor parsing and dispatch, simple USB TX aggregation hooks, and USB TX descriptor construction/checksum.
- Important symbols: `rtl8192cu_endpoint_mapping()` plus helpers decide queue-to-endpoint layout from chip registers; `rtl8192cu_mq_to_hwq()` and `_rtl8192cu_mq_to_descq()` map mac80211 queues to hardware/descriptor queues; `rtl92cu_rx_query_desc()` parses RX descriptors; `_rtl_rx_process()` strips descriptors and calls `ieee80211_rx()`; `rtl92cu_tx_fill_desc()` builds USB TX descriptors and appends checksum via `_rtl_tx_desc_checksum()`.
- Dependencies: USB core state (`rtl_usb`, URBs, endpoints), shared 8192C RX signal translation from `mac.c`, local descriptor helpers from `trx.h`, and FW-common queue/rate constants.
- Integration role: concrete transport bridge between mac80211 frames and USB bulk URBs for the CU variant.
- Risks: endpoint configuration validation is strict and returns `-EINVAL` if probed endpoint count mismatches runtime register state; `_rtl_rx_process()` contains a suspicious pointer expression `rxdesc + RTL_RX_DESC_SIZE` where `rxdesc` is `__le32 *`, so the unit is 32-bit words, not bytes; TX post/cleanup hooks are effectively stubs.
- Study notes: compare closely with `rtl8192ce/trx.c` to isolate transport-specific behavior; the USB descriptor checksum path is CU-specific and absent from the PCIe variant.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/trx.h`
- Purpose: CU USB TRX constants, RX/TX descriptor bitfield helpers, USB aggregation enums, and public transport prototypes.
- Important symbols: URB counts/sizes, endpoint queue-select bits, `rx_drv_info_92c`, RX descriptor getters, TX descriptor setters including checksum field setter, and exported RX/TX entry points.
- Dependencies: shared rtlwifi/mac80211 types and endian bit helpers.
- Integration role: ABI/helper header for CU USB descriptor formatting and endpoint logic.
- Risks: descriptor helper coverage is partial and CU-specific; naming overlaps with CE/common structures can cause confusion; `RTL_RX_DESC_SIZE`/`RTL_TX_HEADER_SIZE` are used by `.c` but defined outside this header.
- Study notes: the helper split mirrors the transport: only fields needed by USB paths are exposed here.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/Makefile`
- Purpose: Kbuild file for the `rtl8192d-common` shared object set.
- Important symbols: `rtl8192d-common-objs` lists common DM/FW/HW/PHY/RF/TRX code; `obj-$(CONFIG_RTL8192D_COMMON)` emits `rtl8192d-common.o`.
- Dependencies: build-time only.
- Integration role: shows 8192D common code is split as a reusable support module, unlike the monolithic CU object.
- Risks: none visible.
- Study notes: useful contrast with the CU build organization.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/def.h`
- Purpose: 8192D-specific hardware definitions: version encoding, RF/path constants, queue selectors, channel plans, and a few shared helper structs.
- Important symbols: `enum version_8192d`, IC/RF/cut masks and predicates (`IS_92D_*`, `IS_1T1R`, etc.), `enum rf_optype`, `enum rtl_desc_qsel`, `enum channel_plan`, `struct phy_sts_cck_8192d`, `struct h2c_cmd_8192c`, and `struct txpower_info`.
- Dependencies: this file is self-contained within the visible subset and defines many macros other variants inherit conceptually.
- Integration role: version/board decoding foundation for 8192D-common code and a source of shared enums like descriptor queue selectors.
- Risks: heavy macro encoding of chip identity is hard to audit; several names still reference 8192C (`h2c_cmd_8192c`) inside 8192D definitions, reflecting cross-generation reuse.
- Study notes: even when researching CU/CE code, this file clarifies common queue selector meanings (`QSLT_*`) and the style of Realtek version-bit encoding.
