## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_chip.c`
- Purpose: chip-level hardware control for ZD1211/ZD1211B, including register I/O wrappers, EEPROM/POD parsing, PHY/HMAC init, channel changes, beacon interval programming, LED control, TSF reads, and radio/RX/TX enablement.
- Important symbols: `zd_chip_init_hw()`, `read_pod()`, `hw_reset_phy()`, `hw_init_hmac()`, `zd_chip_set_channel()`, `zd_chip_control_leds()`, `zd_ioread32v_locked()`/`zd_iowrite32a_locked()`; `inc_addr()` encodes the control-register byte-addressing vs other word-addressing split.
- Dependencies/integration: sits between `zd_mac` and `zd_usb`/`zd_rf`; uses mac80211 types (`wiphy`, interface types), EEPROM constants from `zd_chip.h`, and RF callbacks from `zd_rf.c`.
- Risks: many paths require `chip->mutex` plus PHY register lock discipline; several large magic register tables are ABI-sensitive; channel calibration arrays are indexed as `channel - 1`; `read_values()` tail extraction uses `i % 3`, which looks surprising and seems only obviously safe for the visible 14-channel callers.
- Study notes: init order is firmware-reg-base read -> disable GPI/interrupts -> read EEPROM feature bits -> PHY/HMAC reset -> RF init -> calibration table load -> ID print; zero-address entries in `zd_iowrite16a_locked()`/`zd_iowrite32a_locked()` are batch split markers, not real writes.

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_chip.h`
- Purpose: central hardware ABI header for the ZD1211 family: register map, EEPROM/firmware layout, chip state, I/O helpers, LED/beacon/multicast helpers, and public chip APIs.
- Important symbols/configuration: `CTL_REG()`, `E2P_DATA()`, `FWRAW_DATA()`, hundreds of `ZD_CR*`/`CR_*` register constants, rate/filter/interrupt bitfields, `struct zd_chip`, `struct zd_mc_hash`, and inline locked I/O helpers.
- Dependencies/integration: includes mac80211, `zd_rf.h`, and `zd_usb.h`; this is the glue contract shared by MAC, RF, and USB layers.
- Risks: constants are hardware-protocol-critical; comments document non-obvious semantics like `UNLOCK_PHY_REGS`; `struct zd_chip` bitfields mirror EEPROM-derived capabilities and drive runtime behavior, so layout/meaning drift would be costly.
- Study notes: control registers are modeled as 8-bit hardware registers at word-spaced addresses; firmware register offsets are indirect via `FWRAW_REGS_ADDR`; multicast hash logic always preserves broadcast reception via bit 63.

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_def.h`
- Purpose: shared low-level definitions: `zd_addr_t`, debug logging wrappers, debug-only assertions, and debug-only memory poisoning.
- Important symbols: `dev_dbg_f*` macros, `ZD_ASSERT()`, `ZD_MEMCLEAR()`.
- Dependencies/integration: used broadly across the Zydas driver to keep debug output uniform and to make lock/state assumptions explicit in `DEBUG` builds.
- Risks: `ZD_ASSERT()` and `ZD_MEMCLEAR()` disappear in non-`DEBUG` builds, so they are diagnostics only; logic must not rely on them for correctness.
- Study notes: `dev_dbg_f()` prefixes logs with `__func__`, which makes trace reading easier when following long init or reset sequences.

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_mac.c`
- Purpose: mac80211-facing layer implementing device bring-up/teardown, rate/channel tables, TX control-set construction, RX parsing, ACK tracking, beacon programming, filter/multicast setup, and periodic housekeeping.
- Important symbols: `zd_ops`, `zd_rates[]`, `zd_retry_rates[]`, `zd_channels[]`, `zd_op_start()/stop()`, `zd_mac_config_beacon()`, `filter_ack()`, `zd_mac_rx()`, `zd_restore_settings()`, `link_led_handler()`, `beacon_watchdog_handler()`.
- Dependencies/integration: drives `zd_chip` for hardware changes, consumes USB callbacks (`zd_mac_tx_failed()`, `zd_mac_tx_to_dev()`), and exports `ieee80211_ops` to mac80211; regulatory hints come from EEPROM regdomain -> alpha2 mapping.
- Risks: ACK matching is heuristic and queue-order sensitive; RX handling intentionally reads some flags without locking; beacon semaphore stalls trigger a device reset; `stats.rate_idx` is only set on a rate-table match, so malformed/unknown rates may report a default zeroed index.
- Study notes: start path is `enable_int -> basic rates/filter/hash -> radio on -> RX/TX on -> hwint on`; AP/IBSS/mesh paths reuse beacon programming plus a watchdog that restarts beacon state if `INT_CFG_NEXT_BCN` stops arriving.

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_mac.h`
- Purpose: MAC/RX/TX wire-format definitions plus the main `struct zd_mac` state container shared across MAC, chip, and USB layers.
- Important symbols: packed `struct zd_ctrlset`, `struct rx_status`, `struct tx_status`, rate/modulation macros (`ZD_CCK_RATE_*`, `ZD_OFDM_RATE_*`), `struct tx_retry_rate`, `struct beacon`, `struct housekeeping`, and `struct zd_mac`.
- Dependencies/integration: includes `zd_chip.h`; the packed structs are device/firmware ABI and are directly pushed onto TX skbs or read from RX/interrupt buffers.
- Risks: control-set/rx-status layout must stay exact; `ack_wait_queue`/`ack_pending` implement internal TX completion bookkeeping and are easy to desynchronize if caller assumptions change; fixed channel/rate array sizes assume 2.4 GHz only.
- Study notes: helper macros distinguish “pure” rate from modulation type; `zd_mac_get_perm_addr()` reaches into `wiphy->perm_addr`, which is populated during preinit.

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf.c`
- Purpose: RF abstraction layer that names RF types, initializes/clears RF drivers, validates channel changes, and wraps RF operations with chip PHY-register locking.
- Important symbols: `zd_rf_init_hw()`, `zd_rf_set_channel()`, `zd_switch_radio_on()/off()`, `zd_rf_patch_6m_band_edge()`, `zd_rf_generic_patch_6m()`, `rfs[]`.
- Dependencies/integration: dispatches to per-RF implementations from `zd_rf_al2230.c`, `zd_rf_al7230b.c`, `zd_rf_rf2959.c`, and `zd_rf_uw2453.c`; invoked by `zd_chip`.
- Risks: only a subset of enumerated RFs is supported; all per-RF function pointers must be populated correctly before use; channel validation is 2.4 GHz only.
- Study notes: `update_channel_int` defaults on, and individual RFs opt out if they own calibration/TX-gain handling themselves.

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf.h`
- Purpose: RF type IDs, RF-register bit-width constants, the `struct zd_rf` vtable/state object, and prototypes for shared/per-chip RF logic.
- Important symbols: RF IDs like `AL2230_RF`, `AL7230B_RF`, `UW2453_RF`; `RF_RV_BITS`; `struct zd_rf` callbacks; `zd_rf_should_update_pwr_int()` and `zd_rf_should_patch_cck_gain()`.
- Dependencies/integration: included by chip and RF implementation files; the function-pointer contract defines how each RF backend plugs into generic chip code.
- Risks: `RF_CHANNEL(ch)` assumes 1-based hardware channels; bit-width constants feed USB RF write framing and must match hardware expectations.
- Study notes: `patch_cck_gain` and `update_channel_int` are policy bits that generic chip code consults after RF selection.

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf_al2230.c`
- Purpose: AL2230/AL2230S RF backend with separate init/channel/radio-on sequences for ZD1211 and ZD1211B silicon.
- Important symbols: `IS_AL2230S()`, `zd1211_al2230_table`, `zd1211b_al2230_table`, `zd1211*_al2230_init_hw()`, `zd1211*_al2230_set_channel()`, `zd1211b_al2230_finalize_rf()`, `zd_rf_init_al2230()`.
- Dependencies/integration: relies on chip EEPROM flags `al2230s_bit` and `new_phy_layout`, uses generic RF write helpers and generic 6M patch hookup.
- Risks: heavy use of undocumented magic register/RF values; B and non-B paths differ materially; finalization toggles `CR203`/`CR240` and optionally `CR9`, so ordering matters.
- Study notes: AL2230S gets extra init writes and different RF values for band-edge behavior; this backend enables both generic 6M band patching and EEPROM-driven CCK gain patching.

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf_al7230b.c`
- Purpose: AL7230B RF backend, again split across ZD1211 vs ZD1211B with separate init tables, finalize routines, channel programming, and a B-specific 6M edge patch.
- Important symbols: `chan_rv`, `std_rv`, `rv_init1/2`, `zd1211*_al7230b_init_hw()`, `zd1211*_al7230b_set_channel()`, `zd1211b_al7230b_patch_6m()`, `zd_rf_init_al7230b()`.
- Dependencies/integration: uses `chip->new_phy_layout` to choose init variants on ZD1211B; installs either generic or custom 6M patch callback into `struct zd_rf`.
- Risks: multiple silicon/layout branches make the init space broad; many values are annotated as vendor-origin tuning deltas, which suggests fragile hardware behavior; only the non-B path enables `patch_cck_gain`.
- Study notes: both channel-set paths do a partial RF/PLL re-sequence instead of only writing channel tables; ZD1211B path finishes via `zd1211b_al7230b_finalize()`.

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf_rf2959.c`
- Purpose: RF2959 backend for older ZD1211 devices.
- Important symbols: `rf2959_table`, `rf2959_init_hw()`, `rf2959_set_channel()`, `rf2959_switch_radio_on()/off()`, `zd_rf_init_rf2959()`.
- Dependencies/integration: plain serial RF writes through generic USB RF-write path; no CR-based fast RF write path here.
- Risks: explicitly rejects ZD1211B; many comments describe uncertain or vendor-derived settings, including “bogus” register references and alternative values.
- Study notes: this backend is simpler than AL/UW variants: init once with a large CR table plus RF register list, then channel changes are just two RF writes.

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf_uw2453.c`
- Purpose: UW2453 backend with the most explicit algorithmic behavior: PLL lock probing, autocal fallback, per-channel synth/VCO programming, and TX gain selection from EEPROM integration values.
- Important symbols: `UW2453_REGWRITE()`, `uw2453_std_synth`, `uw2453_std_vco_cfg`, `UW2453_AUTOCAL_VCO_CFG`, `uw2453_txgain[]`, `struct uw2453_priv`, `uw2453_init_hw()`, `uw2453_set_channel()`.
- Dependencies/integration: uses `chip->pwr_int_values[]` directly for TX gain and disables generic channel-integration updates via `rf->update_channel_int = 0`; allocates backend-private state with `kmalloc_obj`.
- Risks: PLL lock detection depends on interrupt register polling and vendor quirks; `found_config + 1` is intentionally odd and worth preserving; out-of-range TX integration values are logged and skipped rather than failing.
- Study notes: init writes base CR state, RF base registers, tries standard VCO configs on channel 1, falls back to autocal if no lock, and stores the chosen config for later channel changes.

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_usb.c`
- Purpose: USB transport layer for probe/reset/disconnect, firmware upload, interrupt URBs, RX/TX URBs, register read/write requests, RF serial writes, and stall recovery.
- Important symbols: `usb_ids[]`, `upload_firmware()`, `zd_usb_enable_int()/disable_int()`, `rx_urb_complete()`, `tx_urb_complete()`, `zd_usb_ioread16v()`, async `zd_usb_iowrite16v_*()`, `zd_usb_rfwrite()`, `probe()`, `pre_reset()/post_reset()`.
- Dependencies/integration: binds to Linux USB core and firmware loader, hands RX/TX/interrupt events to `zd_mac`, and exposes the chip-facing register/RF access primitives used by `zd_chip`.
- Risks: interrupt handling multiplexes register-read completions, retry-failed notices, and `CR_INTERRUPT` notifications; RX fragmentation/merged-frame handling is heuristic; many timeout paths escalate to reset; firmware version mismatch has a special alternate upload flow.
- Study notes: preinit MAC address read works before full firmware load via `zd_usb_read_fw()`; TX uses URB watermarks plus a watchdog reset; read-reg requests rely on an interrupt completion path and retry up to 20 times if overridden by unrelated firmware interrupts.

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_usb.h`
- Purpose: USB-side constants, control/interrupt request structs, RX/TX/interrupt state containers, and exported USB-layer APIs.
- Important symbols/configuration: endpoint IDs, control request IDs, transfer-size/count limits, `struct usb_req_read_regs`, `struct usb_req_write_regs`, `struct usb_req_rfwrite`, `struct zd_usb_interrupt`, `struct zd_usb_rx`, `struct zd_usb_tx`, `struct zd_usb`.
- Dependencies/integration: consumed by chip/MAC code and implemented in `zd_usb.c`; constants like `USB_MAX_IOREAD16_COUNT` bound the batching logic in chip register helpers.
- Risks: `req_buf[64]` is intentionally tight and guarded with `BUILD_BUG_ON`/`BUG_ON`; `read_regs.buffer` is fixed at `USB_MAX_EP_INT_BUFFER`; `in_async`/`urb_async_waiting` define a fragile write-batching state machine.
- Study notes: endpoint 4 (`EP_REGS_OUT`) is reused for register and RF command traffic; queue watermarks are small (`HIGH=5`, `LOW=2`), reflecting limited USB TX concurrency.

## `sources/bpf-next/drivers/net/wwan/Kconfig`
- Purpose: Kconfig menu for WWAN core and several WWAN drivers.
- Important symbols: `CONFIG_WWAN`, `CONFIG_WWAN_DEBUGFS`, `CONFIG_WWAN_HWSIM`, `CONFIG_MHI_WWAN_CTRL`, `CONFIG_MHI_WWAN_MBIM`, `CONFIG_QCOM_BAM_DMUX`, `CONFIG_RPMSG_WWAN_CTRL`, `CONFIG_IOSM`, `CONFIG_MTK_T7XX`.
- Dependencies/integration: `WWAN` gates the submenu; individual drivers declare bus/platform deps and some `select RELAY` or `NET_DEVLINK` integration.
- Risks: build availability is dependency-heavy, especially for MHI/RPMSG/PCI; `WWAN_DEBUGFS` is `default y` only when enabled and `DEBUG_FS` exists.
- Study notes: `IOSM` and `MTK_T7XX` are the WWAN drivers visible elsewhere in this subset; `MHI_WWAN_MBIM` documents rtnetlink link creation for extra MBIM sessions.

## `sources/bpf-next/drivers/net/wwan/Makefile`
- Purpose: top-level build map for WWAN drivers.
- Important symbols: `obj-$(CONFIG_WWAN) += wwan.o`, plus per-driver module entries for hwsim, MHI, Qualcomm, RPMSG, IOSM, and T7xx.
- Dependencies/integration: ties Kconfig symbols to built objects and subdirectories.
- Risks: none in logic; correctness is purely symbol-to-object mapping.
- Study notes: the WWAN core is `wwan.o` built from `wwan_core.o`, while larger drivers like IOSM and T7xx live in subdirectories.

## `sources/bpf-next/drivers/net/wwan/iosm/Makefile`
- Purpose: build composition for the Intel IOSM WWAN driver.
- Important symbols: `iosm-y` object list, `iosm-$(CONFIG_WWAN_DEBUGFS)` conditional debugfs/trace objects, `obj-$(CONFIG_IOSM) := iosm.o`.
- Dependencies/integration: produces one monolithic `iosm.o` from many IPC-related translation units.
- Risks: object-list drift would silently change feature coverage; debugfs objects only appear when `CONFIG_WWAN_DEBUGFS` is on.
- Study notes: the visible subset touches channel config, coredump, debugfs, and devlink pieces of this larger driver.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_chnl_cfg.c`
- Purpose: static modem channel/pipe configuration table plus a getter that materializes per-channel settings.
- Important symbols: `modem_cfg[]`, `IPC_MEM_MAX_*` buffer/TD limits, `IRQ_ACC_BACKOFF_MUX`, `ipc_chnl_cfg_get()`.
- Dependencies/integration: uses `linux/wwan.h` port types and constants from `iosm_ipc_mux.h`; other IOSM subsystems call `ipc_chnl_cfg_get()` to initialize channels.
- Risks: getter checks only `index >= ARRAY_SIZE` and does not reject negative values; the comment “reserve element zero for flash channel” does not match the visible table order, so either the comment is stale or consumers use a different indexing convention.
- Study notes: only the MUX IP interface gets a nonzero accumulation backoff (`1000 usec`); flash/coredump shares pipes `0/1` but is the last table entry.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_chnl_cfg.h`
- Purpose: channel-config data model and related constants for IOSM IPC setup.
- Important symbols: `IPC_MEM_TDS_TRC`, `IPC_MEM_MAX_DL_TRC_BUF_SIZE`, `enum ipc_channel_id`, `struct ipc_chnl_cfg`, `ipc_chnl_cfg_get()`.
- Dependencies/integration: includes `iosm_ipc_mux.h` for pipe and MUX constants; used by channel init and devlink/flash setup.
- Risks: this struct is copied around as configuration state, so field meaning must stay stable across subsystems.
- Study notes: `wwan_port_type` bridges the internal pipe/channel notion to WWAN core-visible port classes such as AT, MBIM, or RPC.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_coredump.c`
- Purpose: coredump retrieval helpers for IOSM devlink, including file-list acquisition and per-region data collection.
- Important symbols: `ipc_coredump_collect()`, `ipc_coredump_get_list()`, `MAX_CD_LIST_SIZE`, `MAX_DATA_SIZE`.
- Dependencies/integration: depends on `ipc_devlink_send_cmd()` and `ipc_imem_sys_devlink_read()` to talk to the modem; feeds devlink region snapshots and status updates.
- Risks: `ipc_coredump_collect()` loops until `remaining == 0`, so a successful zero-byte read would stall indefinitely; correctness also depends on `actual_size` having been prevalidated against region size.
- Study notes: `rpsi_cmd_coredump_start` parses and records modem-reported file sizes, while `rpsi_cmd_coredump_end` is used to terminate collection after the last region.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_coredump.h`
- Purpose: packed coredump metadata structures and helper prototypes for the IOSM devlink coredump path.
- Important symbols: `struct iosm_cd_list_entry`, `struct iosm_cd_list`, `struct iosm_cd_table`, `MAX_CD_LIST_SIZE`, `MAX_DATA_SIZE`, `MAX_SIZE_LEN`.
- Dependencies/integration: included by `iosm_ipc_coredump.c` and devlink code; structures clearly mirror a modem-provided binary format.
- Risks: flexible-array packed structs are ABI-sensitive and assume little-endian modem encoding.
- Study notes: filename length is inherited from `IOSM_MAX_FILENAME_LEN`, so the coredump-table ABI is partly defined in another header.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_debugfs.c`
- Purpose: initializes and tears down IOSM debugfs integration under the WWAN debugfs hierarchy.
- Important symbols: `ipc_debugfs_init()`, `ipc_debugfs_deinit()`.
- Dependencies/integration: uses `wwan_get_debugfs_dir()`/`wwan_put_debugfs_dir()` from the WWAN core and delegates trace handling to `ipc_trace_init()`/`ipc_trace_deinit()`.
- Risks: directory creation return values are not checked; trace init failure is non-fatal and only logged as a warning.
- Study notes: debugfs content is namespaced under `KBUILD_MODNAME` beneath the per-device WWAN debugfs directory.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_debugfs.h`
- Purpose: config-gated API for IOSM debugfs setup/teardown.
- Important symbols: real prototypes under `CONFIG_WWAN_DEBUGFS`, empty inline stubs otherwise.
- Dependencies/integration: lets callers invoke debugfs lifecycle unconditionally without adding `#ifdef` noise.
- Risks: silent stubs mean debugfs-dependent behavior must not be relied on elsewhere.
- Study notes: this pattern matches the `Makefile` conditional inclusion of `iosm_ipc_debugfs.o` and `iosm_ipc_trace.o`.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_devlink.c`
- Purpose: IOSM devlink implementation for flash updates, runtime params, coredump region management, and modem command submission.
- Important symbols: global `list[]` of coredump regions, `iosm_devlink_params[]`, `ipc_devlink_flash_update()`, `ipc_devlink_send_cmd()`, `ipc_devlink_coredump_snapshot()`, `ipc_devlink_create_region()`, `ipc_devlink_init()/deinit()`.
- Dependencies/integration: depends on coredump helpers, flash helpers, channel config, IPC IMEM I/O, and devlink core; it also opens a dedicated flash/coredump control channel via `ipc_imem_channel_init()`.
- Risks: `list[]` is static global state and is mutated (`entry`, `actual_size` via `cd_file_info`), so multiple device instances would share it; flash-update dispatch trusts a custom image header/magic and only recognizes `PSI`/`EBL`/`FLS`.
- Study notes: init sequence is `devlink_alloc -> params register -> coredump regions create -> flash channel setup -> devlink register`; snapshot collection sends `coredump_end` only after the last region, which encodes ordering assumptions into the workflow.
