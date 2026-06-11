## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/phy.c`
- Purpose: main PHY/BB/RF control path for RTL8192DE PCI, including BB/RF register access, MAC/BB/RF table loading, bandwidth/channel switching, band switching, IQK/LCK calibration, and RF power-state transitions.
- Important symbols/config: large static tuning tables for 2.4/5 GHz (`rf_reg_pram_c_5g`, `rf_reg_param_for_c_cut_2g`, `rf_imr_param_normal`, `targetchnl_*`, `curveindex_*`), DBI-assisted BB access in `rtl92d_phy_query_bb_reg`/`rtl92d_phy_set_bb_reg`, staged channel switch command engine via `struct swchnlcmd`, and calibration entry points `rtl92d_phy_iq_calibrate`, `rtl92d_phy_lc_calibrate`.
- Dependencies: heavy use of shared rtlwifi/rtl8192d helpers and register macros from `reg.h`, `def.h`, `phy_common.h`, `rf_common.h`, plus local data blobs in `table.c` and cross-file RF helpers in `rf.c`.
- Integration role: this is the hardware bring-up and retune core used by HAL ops; `sw.c` wires many of these functions into `rtl_hal_ops`, and `rf.c` supplies RF-table programming helpers invoked during init and band/channel changes.
- Risks: extremely stateful dual-MAC/dual-PHY logic (`during_mac1init_radioa`, `during_mac0init_radiob`, shared power sequencing), many hard-coded magic register values, calibration retry/timing sensitivity (`mdelay`, `udelay`), and several code paths gate correctness on band/channel assumptions with only warnings.
- Study notes: follow the call chain `rtl92d_phy_bb_config` -> `_rtl92d_phy_bb_config` -> table loaders, then `rtl92d_phy_sw_chnl` -> `_rtl92d_phy_sw_chnl_step_by_step` -> IMR/RF/IQK reload; the IQK matrix fill functions show how raw calibration results are converted into BB compensation registers.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/phy.h`
- Purpose: public interface and constants for the 8192DE PHY layer.
- Important symbols/config: command table sizing (`MAX_PRECMD_CNT`, `MAX_RFDEPENDCMD_CNT`, `MAX_POSTCMD_CNT`), IQK register counts, EEPROM layout offsets (`CT_OFFSET_*`), `enum swchnlcmd_id`, and `struct swchnlcmd`.
- Dependencies: types and enums from mac80211 and rtlwifi common headers; function declarations are consumed by `sw.c`, `rf.c`, `trx.c`, and peer driver files.
- Integration role: defines the callable PHY surface used by HAL ops and channel/power-management logic.
- Risks: the prototype `rtl92c_phy_config_rf_with_feaderfile` appears typoed and mismatched with the implemented `rtl92d_phy_config_rf_with_headerfile`, which is a maintenance hazard if referenced.
- Study notes: the header is a good map for major PHY responsibilities: init, RF config, bandwidth/channel switching, power, and calibrations.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/rf.c`
- Purpose: RF-table programming and cross-PHY power enable/powerdown support for dual-MAC/dual-PHY cases.
- Important symbols/config: `rtl92d_phy_enable_anotherphy`, `rtl92d_phy_powerdown_anotherphy`, and `rtl92d_phy_rf6052_config`; logic chooses whether to load `radioa` or `radiob` tables, sometimes via DBI writes into the “other” PHY.
- Dependencies: BB/RF register access helpers from PHY/common code, register definitions from shared rtl8192d headers, and local table-loading API from `phy.c`.
- Integration role: `rtl92d_phy_rf_config` in `phy.c` delegates here for RF6052 initialization; this file is the RF-side companion to PHY bring-up.
- Risks: correctness depends on subtle remapping of `rfpath`, temporary flag mutation in `rtlhal`, and powerdown decisions based on peer MAC state; mistakes here could program the wrong path or power off an active RF chain.
- Study notes: the key branch is dual-MAC/dual-PHY startup, where interface 0 may initialize radio B and interface 1 may initialize radio A through DBI instead of native access.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/rf.h`
- Purpose: minimal RF helper declarations for the 8192DE RF init/power-control path.
- Important symbols/config: prototypes for RF6052 configuration and “another PHY” enable/powerdown helpers.
- Dependencies: consumed by `phy.c` and potentially other local driver units.
- Integration role: exposes the RF-side entry points used during PHY bring-up and band switching.
- Risks: very small surface, but behavior behind these helpers is highly stateful and tied to dual-PHY coordination.
- Study notes: use this header with `rf.c` and the RF-init branches inside `phy.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/sw.c`
- Purpose: software/HAL registration unit for the PCI 8192DE driver, including firmware request setup, module parameters, PCI IDs, and exported `rtl_hal_ops`.
- Important symbols/config: `rtl8192de_hal_ops`, `rtl92de_hal_cfg`, firmware name `rtlwifi/rtl8192defw.bin`, PCI IDs `0x8193` and `0x002B`, default mod params (`sw_crypto`, IPS/LPS, ASPM, debug knobs), and global spinlocks for shared power/firmware/efuse coordination.
- Dependencies: many local ops implementations from `hw.c`, `phy.c`, `trx.c`, LED, DM, and shared rtl8192d/common helpers.
- Integration role: this is the module glue that binds hardware-specific callbacks into the generic rtlwifi PCI framework.
- Risks: asynchronous firmware request and manually managed firmware buffer require correct lifetime handling; dual-MAC mode alters RX buffer sizing and AMSDU behavior in ways easy to miss.
- Study notes: read `rtl8192de_hal_ops` first to locate the active implementation file for each lifecycle hook.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/sw.h`
- Purpose: exports the global spinlocks shared across 8192DE source files.
- Important symbols/config: `globalmutex_power`, `globalmutex_for_fwdownload`, `globalmutex_for_power_and_efuse`.
- Dependencies: definitions live in `sw.c`; users include this header for cross-file synchronization.
- Integration role: provides coarse driver-wide locking for multi-MAC power and firmware/efuse paths.
- Risks: global locks imply wide critical sections and hidden coupling; correctness depends on consistent lock discipline across files not shown here.
- Study notes: these locks matter most when reading dual-MAC power-on/off code in `phy.c` and `hw.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/table.c`
- Purpose: generated/static register initialization blobs for MAC, PHY, AGC, and RF programming.
- Important symbols/config: exported arrays such as `rtl8192de_phy_reg_2tarray`, `rtl8192de_phy_reg_array_pg`, `rtl8192de_radio[a|b]_2tarray`, internal-PA RF variants, `rtl8192de_mac_2tarray`, and AGC tables for generic/2G/5G.
- Dependencies: array sizes come from `table.h`; values are consumed by PHY/RF init code in `phy.c` and `rf.c`.
- Integration role: these tables are effectively firmware-like hardware scripts embedded in the driver and replayed during bring-up and band-specific AGC loading.
- Risks: opaque magic constants, ordering-sensitive sequences, duplicated near-identical RF arrays, and no inline semantic annotation; any manual edit is high-risk.
- Study notes: compare the `_int_paarray` variants against the default arrays to see how internal 5G PA boards diverge.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/table.h`
- Purpose: declarations and lengths for the static register tables.
- Important symbols/config: all `*_ARRAYLENGTH` constants and corresponding `extern u32 ...array[]` declarations.
- Dependencies: included by PHY/RF code that replays the tables.
- Integration role: provides compile-time contracts between generated data blobs and the init loops that step through them in units of 2 or 3 words.
- Risks: length constants must stay synchronized with the arrays and with the consuming loop stride; a mismatch would corrupt initialization.
- Study notes: the array-length constants reveal which tables are paired key/value streams versus triplets with masks.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/trx.c`
- Purpose: TX descriptor construction and queue kick logic for 8192DE PCI transmit paths.
- Important symbols/config: `_rtl92de_map_hwqueue_to_fwqueue`, early-mode header insertion, `rtl92de_tx_fill_desc`, `rtl92de_tx_fill_cmddesc`, descriptor ownership check, and `rtl92de_tx_polling`.
- Dependencies: relies on descriptor bitfield setters/macros from shared code, DMA mapping APIs, MAC/PHY state in `rtl_priv`, and descriptor layout from `trx.h`.
- Integration role: this is the data-plane serializer that translates mac80211 TX metadata into the hardware TX descriptor ABI.
- Risks: many conditionals on band/rate/bandwidth/QoS/AMPDU/security; DMA mapping errors simply return without obvious caller recovery here; early-mode modifies skb headroom and requires exact descriptor offsets.
- Study notes: `rtl92de_tx_fill_desc` is the best place to understand hardware queue selection, rate forcing, encryption flags, and 40 MHz subcarrier encoding.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/trx.h`
- Purpose: transmit/receive descriptor constants and the packed 8192DE TX descriptor ABI.
- Important symbols/config: `TX_DESC_SIZE`, `RX_DESC_SIZE`, `USB_HWDESC_HEADER_LEN`, `clear_pci_tx_desc_content`, and `struct tx_desc_92d` bitfields covering queue select, rate control, RTS/CTS, aggregation, security, DMA addresses, and next-descriptor pointers.
- Dependencies: used by `trx.c` and likely shared descriptor accessor macros from common rtlwifi code.
- Integration role: documents the binary layout that software writes and hardware consumes.
- Risks: packed bitfield structs are compiler- and endianness-sensitive, so the code mostly relies on accessor macros; any direct struct interpretation outside this pattern would be fragile.
- Study notes: the first 40 bytes are the meaningful programmed descriptor region; `clear_pci_tx_desc_content` intentionally zeros only up to `TX_DESC_NEXT_DESC_OFFSET`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/Makefile`
- Purpose: kernel build recipe for the USB RTL8192DU variant.
- Important symbols/config: object list includes `dm.o fw.o hw.o led.o phy.o rf.o sw.o table.o trx.o`; module target is `rtl8192du.o` gated by `CONFIG_RTL8192DU`.
- Dependencies: assumes matching source files in the same directory and Kbuild integration from the parent rtlwifi tree.
- Integration role: defines the compilation unit composition for the 8192DU driver.
- Risks: build wiring only; correctness depends on object list matching the actual implemented variant split.
- Study notes: this variant mirrors the DE file layout but targets USB instead of PCI.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/dm.c`
- Purpose: dynamic-management routines for the USB 8192DU variant, especially DIG, RSSI reporting, false-alarm handling, tx power tracking, and a 1R/2R CCA mode switch.
- Important symbols/config: `rtl92du_dm_init`, `rtl92du_dm_watchdog`, `rtl92du_dm_pwdb_monitor`, and the 5 GHz single-MAC-only `rtl92du_dm_1r_cca` heuristic with thresholds 35/30.
- Dependencies: mostly shared rtl8192d DM/common helpers (`rtl_dm_diginit`, `rtl92d_dm_*`, H2C command helper) plus local state in `rtl_priv`.
- Integration role: watchdog-time RF/baseband adaptation layer invoked after hardware init.
- Risks: the `CCA_1R` path has an “Is this branch reachable?” comment, suggesting uncertainty; watchdog short-circuits on several power-state flags, so debugging “DM not running” requires checking gating state first.
- Study notes: the file is intentionally thin and delegates most adaptive algorithms to shared rtl8192d common code.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/dm.h`
- Purpose: DM entry-point declarations for the 8192DU USB variant.
- Important symbols/config: `rtl92du_dm_init` and `rtl92du_dm_watchdog`.
- Dependencies: used by `hw.c` or module glue to start and run periodic dynamic management.
- Integration role: minimal public surface for USB-variant DM.
- Risks: none in the header itself.
- Study notes: almost all interesting behavior is in `dm.c` and shared `dm_common` helpers.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/fw.c`
- Purpose: firmware download/bootstrap path for 8192DU.
- Important symbols/config: `rtl92du_download_fw`, firmware-header parsing via `GET_FIRMWARE_HDR_*`, optional 32-byte header skip, MCU self-reset if RAM code is already running, and shared helpers `rtl92d_enable_fw_download`, `rtl92d_write_fw`, `rtl92d_fw_free_to_go`, `rtl92d_fw_init`.
- Dependencies: shared rtl8192d firmware-common APIs and register definitions, plus firmware buffer ownership from the surrounding driver.
- Integration role: called during USB hardware initialization before normal firmware command traffic starts.
- Risks: assumes the in-memory firmware buffer is already loaded and sized correctly; always calls `rtl92d_fw_init` on exit, even after the “already downloaded” path.
- Study notes: this file is a compact wrapper around common rtl8192d firmware transport logic.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/fw.h`
- Purpose: firmware download API declaration for 8192DU.
- Important symbols/config: `rtl92du_download_fw`.
- Dependencies: consumed by USB hardware init code.
- Integration role: exposes the firmware bootstrap hook.
- Risks: none in the header itself.
- Study notes: pair with `hw.c` init flow to see when firmware is fetched versus when PHY/RF config runs.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/hw.c`
- Purpose: main hardware-init, mode-control, beacon/control-register, queue/LLT, and shutdown logic for the USB 8192DU variant.
- Important symbols/config: init helpers for reserved pages, LLT table, queue priorities, WMAC/EDCA/adaptive controls, `_rtl92du_init_power_on`, `rtl92du_hw_init`, media-status handling, BSSID filtering, beacon setup, interrupt stubs, and full adapter poweroff in `_rtl92du_poweroff_adapter`/`rtl92du_card_disable`.
- Dependencies: shared rtl8192d common helpers for MAC coexistence, PHY/RF config, firmware commands, LLT writes, IQK/LCK, security CAM, beacon control, and USB transport state (`rtl_usb`).
- Integration role: this is the USB variant’s central lifecycle file, equivalent to the PCI `sw.c`+`hw.c` bring-up/shutdown path, and it orchestrates PHY/RF/firmware/queue initialization order.
- Risks: long sequencing-heavy init and teardown with many magic register writes; several branches depend on `macphymode`, endpoint count, queue selection, and band. A failed step often returns early after partial init. Interrupt enable/disable/update are intentionally empty, so behavior relies on USB polling/URB flow elsewhere.
- Study notes: start with `rtl92du_hw_init`; it shows the actual bring-up order: MAC power-on -> LLT -> firmware -> MAC/queue config -> BB -> RF -> BB/RF post-config -> security -> IQK/LCK -> DM init.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/hw.h`
- Purpose: public hardware-control declarations for the USB 8192DU variant.
- Important symbols/config: init/shutdown hooks, HW register get/set wrappers, network-type/BSSID/beacon operations, interrupt stubs, and `rtl92du_linked_set_reg`.
- Dependencies: consumed by `sw.c`-style module glue and other local units.
- Integration role: defines the HAL-facing hardware API surface.
- Risks: none in the header; the complexity sits behind the implementations.
- Study notes: good checklist of the per-device hooks that differ from the PCI variant.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/led.c`
- Purpose: LED control stub for 8192DU.
- Important symbols/config: `rtl92du_led_control` is intentionally empty because “The hardware has control.”
- Dependencies: called through HAL ops by higher-level status changes.
- Integration role: satisfies the LED callback without software-driven GPIO/LED sequencing.
- Risks: if a board actually needs software LED handling, this no-op would silently suppress it.
- Study notes: the meaningful LED policy for this variant is hardware-register setup in `hw.c`, not runtime blinking logic here.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/led.h`
- Purpose: LED callback declaration for 8192DU.
- Important symbols/config: `rtl92du_led_control`.
- Dependencies: used by HAL registration.
- Integration role: exposes the stubbed LED handler.
- Risks: none in the header.
- Study notes: minimal wrapper; all substantive LED behavior is absent by design.
