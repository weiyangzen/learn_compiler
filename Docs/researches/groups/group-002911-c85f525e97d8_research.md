## `sources/bpf-next/drivers/net/wireless/rsi/rsi_mgmt.h`
- Purpose: central RSI wireless management/firmware ABI header. It defines frame types, bitfields, queue/rate/channel constants, EEPROM/WoWLAN/power-save knobs, and the packed request/response structs exchanged with firmware.
- Important symbols: `enum cmd_frame_type`, `struct rsi_cmd_desc*`, `struct rsi_vap_caps`, `struct rsi_set_key`, `struct rsi_request_ps`, `struct rsi_bgscan_*`, plus helpers like `rsi_get_queueno()`, `rsi_get_length()`, `rsi_set_len_qno()`. Dependencies are `rsi_boot_params.h`, `rsi_main.h`, Linux 802.11 types, and endian helpers.
- Integration/risk/study notes: this is ABI-critical because nearly every packed struct layout and bit position must match device firmware exactly. Risks are silent breakage from padding/endianness mistakes, duplicated/overloaded bit values across contexts, and many magic constants with little local validation. Study it as the contract layer for all RSI mgmt/data control paths.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_ps.h`
- Purpose: RSI power-save state/model header. It declares PS state enums, firmware sleep parameter structs, host-side PS configuration storage, and entry points for enable/disable/confirm flows.
- Important symbols: `enum ps_state`, `struct ps_sleep_params`, `struct rsi_ps_info`, and functions like `rsi_enable_ps()`, `rsi_disable_ps()`, `rsi_handle_ps_confirm()`, `rsi_conf_uapsd()`. It depends on `rsi_main.h` types indirectly via prototypes.
- Integration/risk/study notes: `struct ps_sleep_params` is embedded in management frames from `rsi_mgmt.h`, so its packed layout is firmware-facing. Risks are state-machine desync (`PS_ENABLE_REQ_SENT`/`PS_ENABLED`) and mismatched default timing constants. Read together with management request assembly and PS confirm handling.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_sdio.h`
- Purpose: RSI SDIO transport definition header. It names interrupt/status registers, defines SDIO interrupt decoding, and stores transport runtime state for the SDIO device instance.
- Important symbols: `enum sdio_interrupt_type`, `RSI_GET_SDIO_INTERRUPT_TYPE`, register offsets like `RSI_DEVICE_BUFFER_STATUS_REGISTER`, and `struct rsi_91x_sdiodev` with RX thread state and block-size/buffer tracking. Depends on Linux MMC/SDIO headers and `rsi_main.h`.
- Integration/risk/study notes: this is the SDIO glue contract for low-level I/O code elsewhere. Risks are register-constant misuse, transport-specific queue/buffer counters diverging from firmware state, and the macro-based interrupt decoding being easy to misunderstand. Study with the SDIO implementation source that consumes these fields.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_usb.h`
- Purpose: RSI USB transport definition header. It defines USB IDs, vendor request constants, endpoint sizing, RX control blocks, and the USB-device runtime container.
- Important symbols: `RSI_USB_VENDOR_ID`, `RSI_USB_PID_9113/9116`, `struct rx_usb_ctrl_block`, `struct rsi_91x_usbdev`, plus USB-specific inline stubs `rsi_usb_check_queue_status()` and `rsi_usb_event_timeout()`. Depends on `rsi_main.h` and `rsi_common.h`.
- Integration/risk/study notes: the inline queue-status/event-timeout behavior shows USB bypasses queue fullness checks used on other buses. Risks are fixed buffer sizing (`RSI_USB_BUF_SIZE`, `RSI_MAX_RX_USB_PKT_SIZE`) and endpoint assumptions hard-coded into shared logic. Study it as the transport capability surface for USB-backed RSI devices.

## `sources/bpf-next/drivers/net/wireless/silabs/Kconfig`
- Purpose: top-level Silicon Labs wireless vendor menu in Kconfig.
- Important symbols/config: `config WLAN_VENDOR_SILABS` gates vendor visibility; it sources `drivers/net/wireless/silabs/wfx/Kconfig` when enabled.
- Integration/risk/study notes: purely configuration plumbing. Risk is minimal; main study point is that all Silabs wireless support in this subset hangs from this vendor switch.

## `sources/bpf-next/drivers/net/wireless/silabs/Makefile`
- Purpose: build-system hook for the Silabs wireless subtree.
- Important symbols/config: `obj-$(CONFIG_WFX) += wfx/` conditionally descends into the WF200 driver directory.
- Integration/risk/study notes: minimal but important for module composition. If `CONFIG_WFX` is unset, nothing under `wfx/` builds.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/Kconfig`
- Purpose: config entry for the `wfx` driver.
- Important symbols/config: `config WFX` is tristate, depends on `MAC80211`, requires `SPI || MMC`, and blocks `WFX=y` with `MMC=m` via `depends on MMC || !MMC`.
- Integration/risk/study notes: the help text captures a key integration constraint: SDIO vendor IDs are unreliable, so DT declaration is required to avoid probe conflicts. Study this before looking at probe logic in `bus_sdio.c`.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/Makefile`
- Purpose: object list and bus-specific composition for the WF200 driver.
- Important symbols/config: `wfx-y` lists core objects; `wfx-$(CONFIG_SPI)` adds `bus_spi.o`; `wfx-$(subst m,y,$(CONFIG_MMC))` ensures `bus_sdio.o` is linked both for built-in and modular MMC. `CFLAGS_debug.o = -I$(src)` supports tracepoint generation.
- Integration/risk/study notes: important build nuance is the `subst m,y` trick, which avoids placing `bus_sdio.o` into `wfx-m`. Good file to read first for the module’s high-level shape.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/bh.c`
- Purpose: bottom-half engine that arbitrates firmware RX indications and TX submissions. It wakes/releases the chip, drains RX messages, sends pending HIF traffic, and acks SDIO reads.
- Important symbols: `device_wakeup()`, `rx_helper()`, `bh_work_rx()`, `tx_helper()`, `bh_work_tx()`, `bh_work()`, `wfx_bh_request_rx()/tx()/poll_irq()`. Depends on bus I/O (`hwio.h`), HIF parsing (`hif_rx.h`, `hif_api_cmd.h`), GPIO wakeup, and queue logic.
- Integration/risk/study notes: this is central concurrency code tying IRQs, completions, firmware buffer accounting, and workqueues together. Risks include sequence-number drift, mismatched `tx_buffers_used`, piggyback/control-register races, and special handling for old firmware wakeup bugs. Study with `bh.h`, `queue.c`, `hif_rx.c`, and bus implementations.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/bh.h`
- Purpose: declares the BH/HIF runtime state embedded in `struct wfx_dev` and exposes BH entry points.
- Important symbols: `struct wfx_hif` fields `ctrl_ready`, `ctrl_reg`, `tx_buffers_empty`, `rx_seqnum`, `tx_seqnum`, `tx_buffers_used`; plus register/request APIs `wfx_bh_register()` and friends.
- Integration/risk/study notes: this header reveals the synchronization model: completions for control-register readiness and HIF command readiness, waitqueue for TX buffer draining, atomic cached control register. ABI risk is low; behavioral risk is in how other files honor these invariants.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/bus.h`
- Purpose: common bus abstraction across SDIO and SPI.
- Important symbols: abstract register IDs `WFX_REG_*`, and `struct wfx_hwbus_ops` with copy, IRQ subscription, lock/unlock, alignment, and wakeup hooks. It also exports `wfx_sdio_driver` and `wfx_spi_driver`.
- Integration/risk/study notes: this is the key separation line between transport code and core driver logic. Risk is that core code assumes alignment/locking semantics that each bus backend must implement correctly.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/bus_sdio.c`
- Purpose: SDIO transport backend: probe/remove, IRQ handling, PM hooks, and register/data copy implementation.
- Important symbols: `struct wfx_sdio_priv`, `wfx_sdio_copy_from_io()/copy_to_io()`, queue-mode buffer ID rotation, DT matches carrying `wfx_platform_data`, `wfx_sdio_probe()`, and suspend/resume WoWLAN handling.
- Integration/risk/study notes: ties DT-compatible selection to firmware/PDS filenames and requires function 1. Risks include buffer-ID wrap semantics (`buf_id_rx % 4`, `buf_id_tx % 32`), mixed in-band vs out-of-band IRQ enablement, and relying on DT because VID/PID is unreliable. Study together with `bus.h`, `main.c`, and SDIO PM behavior.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/bus_spi.c`
- Purpose: SPI transport backend: probe/remove, IRQ hooks, wakeup, reset GPIO use, and endian/word-order adapted SPI transfers.
- Important symbols: `SET_READ/SET_WRITE`, `struct wfx_spi_priv`, `wfx_spi_copy_from_io()/copy_to_io()`, `need_swab` logic for 8-bit and big-endian hosts, reset GPIO pulsing in probe, and SPI/OF ID tables.
- Integration/risk/study notes: the byte-order comments are crucial; this backend compensates for chip register ordering and SPI controller word size. Risks include in-place byte swapping of transmit buffers, const-cast on `sdio_memcpy_toio` equivalent logic, and dependence on correct SPI controller configuration. Study after `bus.h` and `hwio.c`.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/data_rx.c`
- Purpose: converts firmware RX indications into mac80211 receive status and hands frames upward.
- Important symbols: `wfx_rx_cb()`, `wfx_rx_handle_ba()`, mapping of `arg->rxed_rate` to `rx_status`, RSSI conversion, firmware-decrypted flag handling, and offloaded BA negotiation callbacks.
- Integration/risk/study notes: integration is with `hif_rx.c` for indication dispatch and `mac80211` for final delivery. Risks are fixed assumption of 2.4 GHz, rate-index translation errors, and dropping BA action frames after side effects. Good study point for firmware/mac80211 division of labor.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/data_rx.h`
- Purpose: narrow declaration header for RX callback entry from HIF indication handling.
- Important symbols: forward decls for `wfx_vif`, `sk_buff`, `wfx_hif_ind_rx`, and `wfx_rx_cb()`.
- Integration/risk/study notes: low risk; it marks `data_rx.c` as a small, well-isolated layer.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/data_tx.c`
- Purpose: transmit-path implementation from mac80211 skb to firmware HIF TX request, including retry policy caching, queueing, and TX confirmation post-processing.
- Important symbols: retry-policy machinery (`wfx_tx_policy_*`), `wfx_tx()`, `wfx_tx_inner()`, `wfx_skb_tx_priv()`, `wfx_tx_confirm_cb()`, and `wfx_flush()`. Depends on `queue.c`, `hif_api_cmd.h`, `hif_tx_mib.h`, mac80211 rate control, and firmware buffer accounting in BH.
- Integration/risk/study notes: this is a dense correctness hotspot. Risks include rate-fixup assumptions, headroom/alignment dependence, packet ID overloading, policy-cache exhaustion stopping all queues, and subtle cleanup ordering between pending queues and TX status reporting. Study with `data_tx.h`, `queue.c`, `hif_tx.c`, and HIF TX struct definitions.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/data_tx.h`
- Purpose: TX-path type declarations shared across queueing, BH, and confirmation handling.
- Important symbols: `struct wfx_tx_policy`, `struct wfx_tx_policy_cache`, `struct wfx_tx_priv`, and prototypes for TX submission/flush plus skb helpers.
- Integration/risk/study notes: exposes that retry policies are cached by firmware policy slot index (`HIF_TX_RETRY_POLICY_MAX`) and that per-skb driver-private space stores `xmit_timestamp`, `icv_size`, `vif_id`. Misuse of these helpers would corrupt status or pending-queue handling.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/debug.c`
- Purpose: debugfs and trace support: counter dumps, RX stats, TX power loop info, ad hoc PDS upload, and raw HIF message injection.
- Important symbols: `wfx_debug_init()`, `wfx_counters_show()`, `wfx_rx_stats_show()`, `wfx_tx_power_loop_show()`, `wfx_send_pds_write()`, `wfx_send_hif_msg_*()`, and tracepoint symbol-name helpers.
- Integration/risk/study notes: depends on MIB getters, `wfx_send_pds()`, `wfx_cmd_send()`, and `traces.h`. Major risk is the raw `send_hif_msg` debugfs interface: it lets privileged users inject firmware requests directly, so it is powerful but brittle. Good study point for runtime introspection surfaces.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/debug.h`
- Purpose: exposes debugfs initialization and trace symbol-name lookup helpers.
- Important symbols: `wfx_debug_init()`, `wfx_get_hif_name()`, `wfx_get_mib_name()`, `wfx_get_reg_name()`.
- Integration/risk/study notes: small header, mainly used for logging/error reporting in request code and trace output.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/fwio.c`
- Purpose: secure firmware bootstrap and SRAM download pipeline. It initializes config/GPR state, wakes the chip, negotiates DCA boot status, selects the right `.sec` firmware image, and streams it into SRAM.
- Important symbols: DCA/SRAM register map constants, `get_firmware()`, `wait_ncp_status()`, `upload_firmware()`, `load_firmware_secure()`, `init_gpr()`, and top-level `wfx_init_device()`. Depends on `hwio.c`, Linux firmware loading, and `wfx_platform_data.file_fw`.
- Integration/risk/study notes: this is firmware ABI-critical and timing-sensitive. Risks include DMA-unsuitable firmware buffers requiring bounce allocation, strict block alignment (`DNLD_BLOCK_SIZE`), opaque boot-status magic values, and fallback behavior for legacy ROM/API combinations. Study with `hwio.h`, `main.c`, and platform data selection in the bus backends.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/fwio.h`
- Purpose: exports device-initialization/firmware-load entry point.
- Important symbols: `wfx_init_device(struct wfx_dev *wdev)`.
- Integration/risk/study notes: simple interface; most semantic complexity lives in `fwio.c`.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_api_cmd.h`
- Purpose: firmware command/confirmation/indication ABI for operational WLAN actions: scan, join, TX, keys, PM, EDCA, beaconing, link mapping, and RX indications.
- Important symbols: `enum wfx_hif_requests_ids`, `enum wfx_hif_confirmations_ids`, `enum wfx_hif_indications_ids`, `struct wfx_hif_req_tx/cnf_tx`, `struct wfx_hif_ind_rx`, scan/join/PM/key structs, queue/frame-format enums, and `HIF_LINK_ID_*`.
- Integration/risk/study notes: this is the primary on-wire firmware contract consumed by `hif_tx.c`, `hif_rx.c`, `data_tx.c`, and `data_rx.c`. Risks are packed-bitfield layout and version drift; many fields are not validated beyond basic WARNs. Read as the protocol spec for the rest of the `wfx` code.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_api_general.h`
- Purpose: common HIF message header and general-purpose firmware control/status ABI.
- Important symbols: `struct wfx_hif_msg`, `HIF_ID_IS_INDICATION`, status codes `HIF_STATUS_*`, startup indication `struct wfx_hif_ind_startup`, generic indication/error/exception structs, secure-link state enum, and configuration/control GPIO requests.
- Integration/risk/study notes: every HIF message in the driver is wrapped in `struct wfx_hif_msg`, so this header underpins all RX/TX parsing and sequencing. Risks are bitfield packing in the header and treating firmware-returned statuses as positive integers vs Linux negative errno in higher layers.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_api_mib.h`
- Purpose: firmware MIB namespace and payload structs for configuration/state operations outside the command set.
- Important symbols: `enum wfx_hif_mib_ids`, operational power mode, RX/beacon filter types, extended counters, template frame, association mode, U-APSD, retry policy structs, MFP policy, keepalive, and ARP filter entries.
- Integration/risk/study notes: used heavily by `hif_tx_mib.c` and debugfs counter reads. Risks are size-sensitive variable-length structs (`*_table`, retry policy arrays, template frames) and version-sensitive MIB ID selection handled elsewhere.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_rx.c`
- Purpose: dispatches incoming firmware HIF messages to the right host-side handler.
- Important symbols: `wfx_hif_generic_confirm()`, TX confirm handlers, startup/wakeup/event/scan/PM/generic/error/exception handlers, `hif_handlers[]`, and top-level `wfx_handle_rx()`.
- Integration/risk/study notes: this is the RX demux for BH-delivered skbs. Risks include confirm/indication misclassification, reliance on `hif_cmd.lock` to match pending commands, and chip-freeze behavior on async errors/exceptions. Study with `bh.c`, `data_rx.c`, and `hif_tx.c`.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_rx.h`
- Purpose: declaration header for HIF RX dispatch.
- Important symbols: `wfx_handle_rx()`.
- Integration/risk/study notes: minimal header; the important context is that BH owns skb lifetime until it reaches this API.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_tx.c`
- Purpose: host-to-firmware command path: allocation/fill/send of HIF requests, synchronous confirmation waiting, and helpers for scan/join/reset/PM/EDCA/beacon/key/map-link operations.
- Important symbols: `wfx_init_hif_cmd()`, `wfx_cmd_send()`, `wfx_fill_header()`, `wfx_alloc_hif()`, and the many `wfx_hif_*` request builders. Depends on BH completions/workqueue scheduling, `debug.h` name lookups, and `hif_api_*` ABI structs.
- Integration/risk/study notes: this is the synchronous command engine around an asynchronous transport. Risks include timeout paths freezing the chip, reply-buffer sizing errors, and positive firmware status codes being surfaced differently from transport failures. Read with `hif_tx.h`, `bh.c`, and `hif_rx.c`.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_tx.h`
- Purpose: declarations for the HIF command engine and request helpers.
- Important symbols: `struct wfx_hif_cmd` with `lock`, `ready`, `done`, send/recv buffers, and all exported request APIs.
- Integration/risk/study notes: documents the synchronous command model and shows which operations are implemented as dedicated helpers vs MIB writes.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_tx_mib.c`
- Purpose: typed wrappers around `READ_MIB`/`WRITE_MIB` for operational settings, counters, filters, retry policies, power, keepalive, and protection features.
- Important symbols: `wfx_hif_set_output_power()`, `wfx_hif_get_counters_table()`, `wfx_hif_set_template_frame()`, `wfx_hif_set_tx_rate_retry_policy()`, `wfx_hif_set_uapsd_info()`, and many one-MIB-per-helper setters.
- Integration/risk/study notes: this file is the firmware-configuration facade consumed by `sta.c`, `scan.c`, `debug.c`, and `data_tx.c`. Risks are version-conditional MIB selection, flex-array sizing, unit conversions (dBm x10, RSSI to RCPI), and silent assumptions about firmware defaults.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_tx_mib.h`
- Purpose: declaration header for typed MIB helpers.
- Important symbols: exported setters/getters for power, filters, template frames, block-ack, retry policy, ARP filter, U-APSD, slot time, RTS threshold, and counters.
- Integration/risk/study notes: low-risk declaration layer; useful as an index of what firmware MIBs the driver actively uses.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hwio.c`
- Purpose: low-level register/data I/O layer that sits on top of `wfx_hwbus_ops`, including direct register access and indirect SRAM/AHB windowed access.
- Important symbols: `wfx_read32()/write32()`, `wfx_indirect_read()/write()`, `wfx_data_read()/write()`, config/control register helpers, and IGPR accessors. Depends on `bus.h` and emits trace events for all transfers.
- Integration/risk/study notes: central transport abstraction used by BH and firmware loading. Risks include DMA-location assumptions, repeated heap allocation for 32-bit reads/writes, prefetch timeout handling in indirect access, and any mismatch between bus alignment guarantees and callers’ buffer assumptions.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hwio.h`
- Purpose: public API and bit definitions for hardware register access.
- Important symbols: prototypes for direct/indirect read-write functions, `CFG_*` config register bits, `CTRL_*` control register bits, and `IGPR_*` fields.
- Integration/risk/study notes: highly relevant study file because the rest of the driver uses these symbolic bits everywhere. The DMA warning on buffers is important and easy to miss.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/key.c`
- Purpose: mac80211 key-install/remove implementation, translating Linux cipher/key material into firmware HIF key payloads and tracking firmware key slots.
- Important symbols: `wfx_alloc_key()/wfx_free_key()`, `fill_*` helpers for WEP/TKIP/CCMP/SMS4/AES-CMAC, `wfx_add_key()`, `wfx_remove_key()`, and `wfx_set_key()`. Depends on `hif_api_cmd.h` key structs and `hif_tx_mib.h`.
- Integration/risk/study notes: this is security-sensitive glue. Risks include exact byte ordering/sequence-counter layout, AP-vs-STA MIC-key choice for TKIP group keys, slot exhaustion via `key_map`, and limited error reporting (`-EOPNOTSUPP` used for multiple failure modes). Study with firmware key struct definitions.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/key.h`
- Purpose: declaration header for mac80211 key callback.
- Important symbols: `wfx_set_key()`.
- Integration/risk/study notes: minimal; main value is locating the key-management entry point in `sta.c`/`main.c` ops wiring.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/main.c`
- Purpose: core device bring-up/teardown and mac80211 registration. It defines bands/rates/iface combos, assembles `ieee80211_ops`, loads PDS, negotiates firmware capabilities, subscribes IRQs, and registers the hardware.
- Important symbols: `wfx_rates`, `wfx_2ghz_chantable`, `wfx_ops`, `wfx_send_pds()`, `wfx_init_common()`, `wfx_probe()`, `wfx_release()`, `wfx_core_init()/exit()`, and `wfx_api_older_than()`. Depends broadly on all subsystems: bus, firmware I/O, BH, MIB/HIF layers, mac80211.
- Integration/risk/study notes: this is the integration spine of the driver. Risks include many staged initialization transitions (`poll_irq`, temporary `gpio_wakeup = NULL`, multi-TX confirm enablement), capability/version gating, and PDS parsing assumptions. Study this first when building a mental model of the driver lifecycle.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/main.h`
- Purpose: shared core declarations and platform data for bus backends and probe code.
- Important symbols: `struct wfx_platform_data` (`file_fw`, `file_pds`, `gpio_wakeup`, `use_rising_clk`), `wfx_init_common()`, `wfx_probe()`, `wfx_release()`, `wfx_api_older_than()`, `wfx_send_pds()`.
- Integration/risk/study notes: shows how bus-specific probe code selects firmware/PDS assets and wakeup behavior. Small but essential for cross-file wiring.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/queue.c`
- Purpose: queueing layer between mac80211 TX submission and BH firmware transmission, plus pending-frame tracking for confirmations and flush.
- Important symbols: `wfx_tx_lock()/unlock()/flush()`, `wfx_tx_queues_init()`, `wfx_tx_queues_put()`, `wfx_tx_queues_get()`, `wfx_pending_get()/drop()/dump_old_frames()`, and CAB/offchannel selection policy.
- Integration/risk/study notes: concurrency and fairness are the main concerns. Risks include pending-frame counter consistency, scan-time suppression of normal/CAB traffic, and the custom queue-weighting heuristic based on `pending_frames * priority`. Study with `data_tx.c` and `bh.c`.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/queue.h`
- Purpose: declarations for TX queue structures and queue/pending APIs.
- Important symbols: `struct wfx_queue` with `normal`, `cab`, `offchan`, `pending_frames`, `priority`; plus the exported queue and pending-frame functions.
- Integration/risk/study notes: useful for understanding the three queue classes per AC and the lock/flush primitives used across the TX path.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/scan.c`
- Purpose: scan and remain-on-channel orchestration using firmware scan commands and mac80211 async completion callbacks.
- Important symbols: `update_probe_tmpl()`, `send_scan_req()`, `wfx_hw_scan_work()`, `wfx_hw_scan()`, `wfx_cancel_hw_scan()`, `wfx_remain_on_channel_work()`, and related helpers. Depends on template-frame MIBs and HIF scan commands.
- Integration/risk/study notes: firmware scan is serialized under `scan_lock` and reuses the scan machinery for ROC. Risks are timeout/retry heuristics, chunking channels by shared power/NO_IR properties, and interaction with join-in-progress resets. Study with `sta.c` because scan suppresses other traffic and filtering.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/scan.h`
- Purpose: declaration header for scan and ROC work/callbacks.
- Important symbols: `wfx_hw_scan*`, `wfx_scan_complete()`, `wfx_remain_on_channel*`.
- Integration/risk/study notes: low-risk; mostly a map of scan subsystem entry points.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/sta.c`
- Purpose: major mac80211 operations implementation for interface lifecycle, BSS changes, PM, beacon/filter behavior, station/link management, AP start/stop, IBSS join/leave, TIM updates, and thermal suspend/resume handling.
- Important symbols: `wfx_configure_filter()`, `wfx_update_pm()`, `wfx_conf_tx()`, `wfx_reset()`, `wfx_sta_add()/remove()`, `wfx_start_ap()/stop_ap()`, `wfx_join()/wfx_join_finalize()`, `wfx_bss_info_changed()`, `wfx_set_tim()`, `wfx_suspend_resume_mc()`, and PM/WoWLAN stubs.
- Integration/risk/study notes: this is the policy-heavy half of the driver, bridging mac80211 state to firmware settings. Risks include complex sequencing around join/reset/scan/PM, beacon filter toggling during association, link-ID bookkeeping, and many operations depending on correct vif/channel state not locally validated. Study with `main.c`, `scan.c`, `hif_tx*.c`, and `queue.c`.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/sta.h`
- Purpose: declarations for mac80211 callbacks plus a small per-station private structure.
- Important symbols: `struct wfx_sta_priv { link_id, vif_id; }` and prototypes for start/stop/config/filter/AP/scan/PM/channel-context helpers and firmware-event callbacks.
- Integration/risk/study notes: this header is the public surface of the policy/mac80211 layer. It is a good checklist for all driver behaviors implemented in `sta.c`.
