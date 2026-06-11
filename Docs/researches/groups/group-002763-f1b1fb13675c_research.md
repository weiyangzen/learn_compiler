## `sources/bpf-next/drivers/net/wireless/ath/ath9k/init.c`
Purpose: module/bootstrap path for ath9k. It defines module params, low-level register access wrappers, DMA descriptor allocation, softc/hardware initialization, capability publication to mac80211/cfg80211, and module load/unload hooks.

Important symbols/configuration:
- Module params: `ath9k_debug`, `nohwcrypt`, `blink`, `led_active_high`, `btcoex_enable`, `bt_ant_diversity`, `ps_enable`, `use_msi`, optional `use_chanctx`.
- DMI quirk table `ath9k_quirks` forces MSI on select Dell systems via `set_use_msi()`.
- Register ops: `ath9k_ioread32`, `ath9k_iowrite32`, `ath9k_reg_rmw`, `ath9k_multi_ioread32`; serialization depends on `ah->config.serialize_regmode`.
- EEPROM/NVMEM/OF paths: `ath9k_eeprom_request()`, `ath9k_nvmem_request_eeprom()`, `ath9k_of_init()`.
- Device setup path: `ath9k_init_softc()` -> `ath9k_set_hw_capab()` -> `ath9k_init_device()`.

Dependencies:
- Linux device/firmware/OF/NVMEM/DMI/module APIs.
- ath9k HW/core helpers from `ath9k.h`: queue setup, DFS detector, BT coexistence, P2P, crypto, channel/rate init, regulatory, WoW, debugfs.
- mac80211/cfg80211 feature and interface-combination APIs.

Integration role:
- Central constructor/destructor for `struct ath_softc` and `struct ath_hw`.
- Bridges bus-specific code (`ath_pci_bus_ops`, AHB bus ops elsewhere) with common driver state.
- Publishes supported bands, iface combinations, WoW, antennas, powersave, channel-context support to mac80211.

Risks:
- DMA descriptor layout is hardware-sensitive; 4KB boundary skipping logic in `ath_descdma_setup()` is easy to break.
- EEPROM sourcing has several mutually exclusive paths (`EEPROM`, OF firmware blob, NVMEM blob); bad flag transitions (`AH_USE_EEPROM`, `AH_NO_EEP_SWAP`) would misconfigure calibration.
- Cleanup paths are asymmetric: `ath9k_eeprom_release()` runs on several error paths and assumes the firmware reference is valid to release.
- Capability exposure in `ath9k_set_hw_capab()` is compile-time and runtime gated; mismatch with actual HW support would surface as mac80211-level failures.

Study notes:
- Read this with `pci.c`, `main.c`, and `recv.c` to follow probe -> init -> register -> runtime flow.
- Track `common->bus_ops`, `common->ps_ops`, and `ah->reg_ops`; they are the main indirection seams.
- The `if_comb` / `if_comb_multi` tables define concurrency policy visible to userspace.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/link.c`
Purpose: runtime health monitoring and calibration control. It watches for hung TX/RX/HW/PLL conditions, runs PAPRD calibration, and drives ANI/noise-floor survey maintenance.

Important symbols/configuration:
- Hang detection: `ath_tx_complete_check()`, `ath_hw_rx_inactive_check()`, `ath_hw_check()`, `ath_hw_check_work()`.
- PLL workaround: `ath_hw_pll_rx_hang_check()`, `ath_hw_pll_work()`.
- PAPRD: `ath_paprd_activate()`, `ath_paprd_send_frame()`, `ath_paprd_calibrate()`.
- ANI: `ath_ani_calibrate()`, `ath_start_ani()`, `ath_stop_ani()`, `ath_check_ani()`.
- Survey/statistics: `ath_update_survey_nf()`, `ath_update_survey_stats()`.

Dependencies:
- Workqueue/timer infrastructure.
- HW helpers such as `ath9k_hw_check_alive`, `ar9003_get_pll_sqsum_dvc`, PAPRD-specific `ar9003_*` routines, `ath9k_hw_calibrate`, ANI monitor/reset-valid checks.
- mac80211 scheduling via `ieee80211_queue_delayed_work()` / `ieee80211_queue_work()`.

Integration role:
- Acts as the periodic liveness/calibration layer scheduled from `main.c` restart/start paths.
- Feeds survey data used by cfg80211/mac80211 and powers decisions like channel quality reporting.
- PAPRD calibration depends on active TX path and writes back per-chain calibration tables into hardware.

Risks:
- `ath_hw_pll_rx_hang_check()` uses a function-static `count`; if multiple devices share the module, this state is global, not per-device.
- PAPRD training allocates and reuses a synthetic skb, then waits for completion; timeout or partial per-chain failure can leave calibration incomplete.
- ANI timer path mixes PM state, calibration, survey, and reset scheduling; ordering bugs can cause repeated resets or stale survey counters.

Study notes:
- Follow how `common->ani.*` timers are initialized in `init.c`.
- Survey counters are only meaningful after `ath_hw_cycle_counters_update()`; compare with `recv.c` and `main.c` powersave transitions.
- PAPRD is tightly coupled to AR9003-class hardware helpers, so treat it as chipset-specific.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/mac.c`
Purpose: hardware MAC/QCU/DCU control layer. It programs TX queues, interrupt masks, RX/TX DMA stop/start behavior, descriptor parsing, and low-level receive abort / beacon queue setup.

Important symbols/configuration:
- TX queue primitives: `ath9k_hw_setuptxqueue()`, `ath9k_hw_set_txq_props()`, `ath9k_hw_resettxqueue()`, `ath9k_hw_releasetxqueue()`.
- DMA control: `ath9k_hw_txstart()`, `ath9k_hw_numtxpending()`, `ath9k_hw_abort_tx_dma()`, `ath9k_hw_stop_dma_queue()`, `ath9k_hw_stopdmarecv()`.
- RX descriptor decode: `ath9k_hw_rxprocdesc()`.
- Interrupt control: `ath9k_hw_intrpend()`, `ath9k_hw_set_interrupts()`, `ath9k_hw_enable_interrupts()`, `ath9k_hw_disable_interrupts()`, `ath9k_hw_resume_interrupts()`.
- Misc helpers: `ath9k_hw_updatetxtriglevel()`, `ath9k_hw_setrxabort()`, `ath9k_hw_beaconq_setup()`, `ath9k_hw_set_tx_filter()`.

Dependencies:
- Register/macro layer from `hw.h`, `hw-ops.h`, and definitions in `mac.h`.
- Chip revision predicates `AR_SREV_*`.
- Interrupt state in `struct ath_hw` (`imask`, `intr_ref_cnt`, MSI-related fields, tx interrupt masks).

Integration role:
- Supplies the exported HAL-like operations that higher ath9k layers call during start/stop/reset/queue configuration.
- `ath9k_hw_rxprocdesc()` is the main ABI boundary from hardware descriptor format into driver RX status.
- Interrupt-mask construction reflects runtime features like EDMA, autosleep, BB watchdog, MCI, TX/RX mitigation.

Risks:
- Register programming is very revision-sensitive; branches on `AR_SREV_*` are behavioral, not cosmetic.
- Interrupt refcounting is nontrivial: `intr_ref_cnt` semantics depend on caller pairing `disable`, `enable`, and `resume`.
- `ath9k_hw_rxprocdesc()` treats some error bits as mutually exclusive and flags “corrupt descriptor” heuristically; mistakes here can drop good frames or pass bad ones.

Study notes:
- Pair this with `mac.h` for bitfields and with `main.c`/`recv.c` for caller context.
- Queue subtype-to-QCU mapping in `ath9k_hw_setuptxqueue()` is part of the effective hardware contract.
- MSI enablement in `__ath9k_hw_enable_interrupts()` matters only after PCI probe sets `ah->msi_enabled`.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/mac.h`
Purpose: shared MAC/descriptor contract header. It defines TX/RX status structs, queue enums/flags, descriptor layouts, descriptor bitfields, and function prototypes consumed across ath9k.

Important symbols/configuration:
- Timing/queue defaults: `INIT_AIFS`, `INIT_CWMIN`, `INIT_CWMAX`, retry defaults, FIFO thresholds.
- Public status structures: `struct ath_tx_status`, `struct ath_rx_status`, `struct ath_htc_rx_status`.
- On-wire/in-memory descriptor layout: `struct ath_desc`, `struct ar5416_desc`.
- Extensive descriptor bit masks like `AR_RxDone`, `AR_RxFrameOK`, `AR_KeyIdx`, `AR_XmitRate*`, `AR_GI`, `AR_2040`, `AR_STBC*`.
- Queue model: `enum ath9k_tx_queue`, `struct ath9k_tx_queue_info`, `enum ath9k_tx_queue_flags`.
- Rate-series helpers/macros: `set11nTries`, `set11nRate`, `set11nPktDurRTSCTS`, `set11nRateFlags`, `set11nChainSel`.

Dependencies:
- cfg80211 `enum rate_info_bw`.
- Many macros assume `SM/MS` helpers and register definitions from other ath9k headers.

Integration role:
- This is the binary-ish boundary between hardware descriptors and software parsing/programming in `mac.c`, TX, and RX code.
- Exported function declarations here define the MAC-layer surface used elsewhere in ath9k.

Risks:
- Struct packing/alignment on `ath_desc` and `ar5416_desc` is hardware-facing; any change is ABI-breaking for DMA descriptors.
- Bitfield macros are dense and easy to misuse; many encode register/descriptor semantics rather than plain constants.
- `memcpy(..., 10)` patterns elsewhere rely on the first 10 bytes of specific structs here or in related headers staying stable.

Study notes:
- Treat this as a reference map while reading `mac.c` and `recv.c`.
- The distinction between driver-level flags (`ATH9K_RXERR_*`, `ATH9K_TXERR_*`) and raw descriptor bits (`AR_*`) is important.
- `struct ath_tx_info` shows how transmit setup is staged before filling descriptors.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/main.c`
Purpose: main runtime control plane and mac80211 ops implementation. It handles start/stop/reset, interrupts/tasklets, powersave transitions, vif/station/key management, TX queue configuration, scanning/channel-context behavior, TSF, surveys, antenna control, and the `ath9k_ops` registration table.

Important symbols/configuration:
- Powersave helpers: `ath9k_ps_wakeup()`, `ath9k_ps_restore()`, `ath_ps_full_sleep()`.
- Reset flow: `ath_prepare_reset()`, `ath_complete_reset()`, `ath_reset_internal()`, `ath_reset()`, `ath9k_queue_reset()`, `ath_reset_work()`.
- ISR/tasklet: `ath_isr()`, `ath9k_tasklet()`.
- mac80211 callbacks: `ath9k_start`, `ath9k_stop`, `ath9k_tx`, `ath9k_add_interface`, `ath9k_config`, `ath9k_set_key`, `ath9k_bss_info_changed`, `ath9k_ampdu_action`, `ath9k_flush`, etc.
- Channel-context-specific machinery under `CONFIG_ATH9K_CHANNEL_CONTEXT`, including `ath9k_fill_chanctx_ops()`.

Dependencies:
- mac80211 lifecycle and callback APIs.
- Nearly every ath9k subsystem: RX/TX paths, beaconing, BT coexistence, MCI, P2P, ANI, channel context scheduler, crypto/key cache, regulatory/power control.
- Low-level MAC/HW helpers from `mac.c` and other hardware files.

Integration role:
- This is the glue between mac80211 and ath9k internals.
- It coordinates power, interrupt masking, tasklets, workqueues, channel state, and per-vif/per-sta bookkeeping.
- The exported `struct ieee80211_ops ath9k_ops` is the driver’s primary integration contract with mac80211.

Risks:
- Concurrency is complex: `sc->mutex`, `sc_pcu_lock`, `intr_lock`, `sc_pm_lock`, `chan_lock`, IRQ disable/enable, tasklets, and workqueues all interact.
- Key deletion is deferred via `pending_del_keymap`; correctness depends on TX queue inspection and flush behavior.
- Reset paths must preserve/restage TSF, beacon state, ANI, RX/TX engines, and interrupts in the right order.
- Channel-context/offchannel code adds many state transitions; bugs there can stall MCC, ROC, or scan behavior.

Study notes:
- Read in phases: powersave/reset/ISR first, then mac80211 ops, then channel-context block.
- `ath9k_calculate_summary_state()` is the central recomputation point for opmode, BSSID mask, beaconing, TSFOOR usage, and primary STA selection.
- `ath9k_flush()` has different behavior in single-channel vs MCC mode; that matters for key teardown and stop paths.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/mci.c`
Purpose: Bluetooth MCI coexistence runtime logic for AR9003-class hardware. It maintains BT profile state, derives coexistence timing/stomp policy, processes MCI messages/interrupts, allocates MCI DMA buffers, and adjusts WLAN behavior based on BT activity and RSSI.

Important symbols/configuration:
- Profile bookkeeping: `ath_mci_find_profile()`, `ath_mci_add_profile()`, `ath_mci_del_profile()`, `ath_mci_flush_profile()`.
- Coexistence policy: `ath_mci_update_scheme()`, `ath_mci_adjust_aggr_limit()`, `ath_mci_set_concur_txprio()`.
- Message processing: `ath_mci_cal_msg()`, `ath_mci_msg()`, `ath_mci_process_profile()`, `ath_mci_process_status()`, `ath_mci_intr()`.
- Setup/control: `ath_mci_setup()`, `ath_mci_cleanup()`, `ath_mci_enable()`, `ath9k_mci_update_wlan_channels()`, `ath9k_mci_set_txpower()`, `ath9k_mci_update_rssi()`.

Dependencies:
- DMA coherent allocation for scheduler/GPM buffers.
- AR9003 MCI hardware helpers from `ar9003_mci.h` and `ath9k.h`: message senders, state flags, interrupt retrieval, version/channel notification, BT coexistence programming.
- Workqueue via `sc->mci_work`.

Integration role:
- Supplies the BT-side coexistence policy updates consumed by generic BTCOEX code and hardware registers.
- Hooks into reset flow (`RESET_TYPE_MCI`), interrupt flow, RSSI tracking, and 2.4GHz channel changes.

Risks:
- `memcpy(entry, info, 10)` and similar fixed-size copies assume the wire/profile struct prefix stays exactly 10 bytes; that is fragile.
- Coexistence tuning is policy-heavy and hardware-specific; wrong `duty_cycle`, `aggr_limit`, or stomp priorities can degrade either WLAN or BT severely.
- Interrupt handling recycles GPM entries in-place and bails out if reset is pending; partial processing can lose BT state transitions.

Study notes:
- Pair with `mci.h` for counters/limits and with `main.c`/`init.c` to see when MCI gets enabled and how interrupts are surfaced.
- `NUM_PROF(mci)` and the SCO/A2DP/HID/PAN counters drive most policy branches.
- Distinguish “management activity” (`num_mgmt`) from active BT profiles; both affect stomp policy.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/mci.h`
Purpose: MCI coexistence definitions header. It provides buffer sizes, coexistence limits, profile/status structs, counter-manipulation macros, and conditional prototypes/stubs.

Important symbols/configuration:
- Buffer/layout constants: `ATH_MCI_SCHED_BUF_SIZE`, `ATH_MCI_GPM_BUF_SIZE`, `ATH_MCI_GPM_MAX_ENTRY`.
- Coexistence policy constants: default BT period/duty/aggr limit, profile caps, priority thresholds, BT channel count, concurrent-TX hysteresis.
- Channel-map helpers: `MCI_GPM_SET_CHANNEL_BIT`, `MCI_GPM_CLR_CHANNEL_BIT`.
- Profile counters: `INC_PROF`, `DEC_PROF`, `NUM_PROF`.
- Data structs: `ath_mci_profile_info`, `ath_mci_profile_status`, `ath_mci_profile`, `ath_mci_buf`, `ath_mci_coex`.

Dependencies:
- `ar9003_mci.h` for MCI message constants and hardware interface.
- `CONFIG_ATH9K_BTCOEX_SUPPORT` gates real declarations vs no-op inline stubs.

Integration role:
- Defines the in-driver state model that `mci.c` mutates and that BT coexistence logic reads.
- Conditional stubs let the rest of ath9k call MCI helpers without ifdef noise.

Risks:
- `INC_PROF`/`DEC_PROF` encode policy assumptions about profile types and BDR vs EDR; misuse causes silent accounting skew.
- Profile limits are hard-coded and reflected in add-path admission control.
- The struct layout of `ath_mci_profile_info` is effectively shared with raw copied payload prefixes in `mci.c`.

Study notes:
- Use this header as the legend for `mci.c` counter updates.
- The “aggr limit in 0.24/0.25 ms” comments imply timing-sensitive policy units; verify against call sites when reasoning about performance.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/pci.c`
Purpose: PCI transport binding for ath9k. It declares supported device/subsystem IDs, exposes PCI bus ops, handles probe/remove/suspend/resume, configures DMA/IRQ/MSI, and registers the PCI driver.

Important symbols/configuration:
- `ath_pci_id_table[]`: very large mapping of vendor/device/subdevice IDs to `driver_data` quirk bits such as `ATH9K_PCI_BT_ANT_DIV`, `ATH9K_PCI_NO_PLL_PWRSAVE`, `ATH9K_PCI_WOW`, `ATH9K_PCI_AR9565_*`.
- Bus ops: `ath_pci_read_cachesize()`, `ath_pci_eeprom_read()`, `ath_pci_aspm_init()`, packaged in `ath_pci_bus_ops`.
- Probe/remove: `ath_pci_probe()`, `ath_pci_remove()`.
- PM hooks: `ath_pci_suspend()`, `ath_pci_resume()`.
- Registration: `ath_pci_driver`, `ath_pci_init()`, `ath_pci_exit()`.

Dependencies:
- Linux PCI core, DMA mask setup, BAR mapping (`pcim_iomap_regions`), MSI, IRQ registration.
- Common driver entry points `ath9k_init_device()`, `ath9k_deinit_device()`, `ath_isr`, `ath9k_fill_chanctx_ops()`.
- PCIe power-management/register helpers and ath9k ASPM/EEPROM/HW config helpers.

Integration role:
- Concrete instantiation of ath9k for PCI/PCIe devices.
- Supplies EEPROM read callback and ASPM init hook used by common init.
- Feeds `driver_data` quirks into `struct ath_softc`, later consumed in `init.c` platform setup.

Risks:
- The subsystem ID table is operational policy, not metadata; wrong entries change LED polarity, PLL powersave, antenna-diversity, WoW, etc.
- Probe enables MSI optionally before requesting IRQ; interrupt mode affects later hardware interrupt programming.
- ASPM handling has chipset- and BTCOEX-specific side effects, including clearing parent PCIe ASPM bits.

Study notes:
- Follow `driver_data` from this file into `ath9k_init_pcoem_platform()` in `init.c`.
- `ath_pci_eeprom_read()` is the bus-specific backing for calibration reads unless OF/NVMEM override.
- Suspend/resume intentionally only restore PCI-side state; full runtime restart happens elsewhere.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/phy.h`
Purpose: small PHY register/constants header. It defines channel-selection arithmetic, a few PHY register addresses/bitfields, and the LNA-combination enum used by antenna diversity logic.

Important symbols/configuration:
- Channel selectors: `CHANSEL_DIV`, `CHANSEL_2G()`, `CHANSEL_5G()`.
- Register base/macros: `AR_PHY_BASE`, `AR_PHY(_n)`, `AR_PHY_PLL_CONTROL`, `AR_PHY_PLL_MODE`, `AR_PHY_CHIP_ID`.
- Power/gain bitfields: `AR_PHY_TX_PWRCTRL_TX_GAIN_TAB_MAX`, `AR_PHY_TX_GAIN_CLC`, `AR_PHY_TX_GAIN`.
- Spur/CLC bits: `AR_PHY_CLC_TBL1`, `AR_PHY_CLC_I0`, `AR_PHY_CLC_Q0`, `AR_PHY_TIMING11_SPUR_FREQ_SD`.
- `enum ath9k_ant_div_comb_lna_conf`.

Dependencies:
- Intended for inclusion by PHY calibration/tuning code elsewhere, not self-contained.
- Bitfields rely on shared `SM/MS` style helpers.

Integration role:
- Provides register/bit constants for lower-level PHY programming and antenna-diversity algorithms.
- The enum is part of the conceptual contract for LNA combination state.

Risks:
- This is effectively hardware ABI data; incorrect constants would corrupt PHY programming.
- Sparse header means semantics live in consumers; use with caller context only.

Study notes:
- Minimal file; read only alongside actual PHY manipulation code.
- The LNA enum helps interpret antenna-diversity paths referenced from RX handling.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/recv.c`
Purpose: RX data path. It allocates/maps RX buffers, manages legacy and EDMA RX rings/FIFOs, computes RX filters, stops/starts receive engines, preprocesses descriptor/status data, handles fragmentation/powersave/beacons/antenna diversity, and delivers frames to mac80211.

Important symbols/configuration:
- Buffer/ring setup: `ath_rx_init()`, `ath_rx_cleanup()`, `ath_startrecv()`, `ath_stoprecv()`.
- Legacy ring linking: `ath_rx_buf_link()`, `ath_rx_buf_relink()`, `ath_get_next_rx_buf()`.
- EDMA handling: `ath_rx_edma_init()`, `ath_rx_edma_buf_link()`, `ath_edma_get_next_rx_buf()`, `ath_edma_start_recv()`, `ath_edma_stop_recv()`.
- RX filter computation: `ath_calcrxfilter()`.
- RX processing: `ath9k_rx_skb_preprocess()`, `ath9k_antenna_check()`, `ath9k_apply_ampdu_details()`, `ath_rx_count_airtime()`, `ath_rx_tasklet()`.
- Powersave RX helpers: `ath_rx_ps_beacon()`, `ath_rx_ps()`.

Dependencies:
- DMA mapping APIs, skb APIs, mac80211 RX status and delivery functions.
- MAC-layer descriptor parsing from `ath9k_hw_rxprocdesc()` / `ath9k_hw_process_rxdesc_edma()`.
- Common ath helpers for rate/RSSI/postprocess/decrypt handling, DFS/spectral, dynamic ACK, beacon sync, channel-context events.

Integration role:
- This is the main consumer of descriptor ABI from `mac.c`/`mac.h`.
- It feeds survey/ANI/powersave/airtime side effects while moving frames into mac80211.
- RX filter decisions reflect current opmode, scan state, channel width, monitor mode, DFS, dynack, and multi-vif/channel-context state.

Risks:
- Legacy ring handling includes corruption heuristics and self-link avoidance; mistakes can leak buffers or drop valid frames.
- Fragment reassembly is limited to a simple chained-buffer model; malformed or excessive fragments are dropped.
- RX powersave logic mutates `ps_flags` based on beacon/CAB/PS-Poll semantics; ordering errors can strand the chip awake or asleep.
- EDMA and non-EDMA paths are materially different and must stay behaviorally aligned.

Study notes:
- Start with `ath_rx_tasklet()` and jump outward to helper functions as needed.
- Track ownership transitions of `bf->bf_mpdu` and DMA mappings carefully; that is the core safety invariant.
- `ath_calcrxfilter()` is a good summary of what the driver wants the hardware to accept in each runtime mode.
