## `sources/bpf-next/drivers/net/wireless/ath/wil6210/debugfs.c`
- Large debugfs control/inspection surface for the driver: DMA rings, status rings, mailbox, raw memory, WMI injection, PMC, recovery, temperature, link/radio stats, LEDs, suspend stats, and EDMA tuning.
- Key plumbing is `struct dbg_off`, `wil6210_debugfs_init_offset()`, and the `dbg_files`/`*_off` tables, which auto-build many files from field offsets or MMIO offsets. `wil6210_debugfs_init()` wires these into the wiphy debugfs dir and allocates per-node `wil_debugfs_iomem_data`.
- Strong dependencies on runtime PM (`wil_pm_runtime_get/put`), memory-access exclusion (`wil_mem_access_lock`), HALP vote/unvote, WMI commands, PMC helpers, TX/RX ring structures, status rings, and station/VIF state.
- Integration role is operational diagnostics plus live device mutation; many writes directly hit firmware or hardware registers (`wmi_send`, `wmi_led_cfg`, `wmi_link_stats_cfg`, raw MMIO x32 files).
- Risks: file-global selectors like `mem_addr`, `dbg_ring_index`, `dbg_txdesc_index`, `dbg_status_msg_index`, `dbg_sring_index` are explicitly “nasty hack” shared across devices; writable debugfs paths can alter live hardware state; some views dereference transient SKBs/rings and rely on careful locking rather than deep snapshots.
- Study notes: `DEFINE_SHOW_ATTRIBUTE(...)` generates most read-only seq-file fops; `compressed_rx_status` and several EDMA-related knobs must be set before interfaces are up.

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/ethtool.c`
- Implements the driver’s ethtool coalescing API, limited to RX/TX interrupt moderation in microseconds.
- `wil_ethtoolops_get_coalesce()` reads moderation enable/threshold registers under `wil->mutex` and runtime PM. `wil_ethtoolops_set_coalesce()` validates values, rejects monitor mode, stores them in `wil->tx_max_burst_duration` / `wil->rx_max_burst_duration`, then calls `wil->txrx_ops.configure_interrupt_moderation()`.
- Depends on register helpers (`wil_r`), PM runtime, the main mutex, cfg80211’s `get_drvinfo`, and TX/RX ops selected elsewhere.
- Integration role is the user-facing hook for `ethtool -c/-C`, feeding the interrupt programming done in `interrupt.c`.
- Risks: only `*_coalesce_usecs` are honored; other ethtool coalescing fields are ignored. Bad requests dump the raw `struct ethtool_coalesce` for debugging.

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/fw.c`
- Thin firmware-loader wrapper translation unit: publishes supported firmware filenames to the kernel and provides a 32-bit MMIO memset helper required by this hardware.
- `MODULE_FIRMWARE(...)` advertises default, Sparrow+, Talyn, and board-file blobs. `wil_memset_toio_32()` writes in 32-bit chunks using `__raw_writel`.
- Includes `fw_inc.c`, which carries the real parser/loader algorithm.
- Integration role is mostly build/organization: it binds Linux firmware infrastructure, hardware-specific MMIO helpers, and the shared loader logic.
- Risk/study note: the `#include "fw_inc.c"` pattern is intentional but unusual; navigation requires treating `fw.c` + `fw_inc.c` as one logical unit.

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/fw.h`
- Defines the on-disk firmware/board-file ABI: record types, packed record headers, variable-length payload layouts, magic values, and file-header metadata.
- Important symbols are `WIL_FW_SIGNATURE`, `WIL_FW_FMT_VERSION`, `enum wil_fw_record_type`, and packed records for data/fill/comment/action/direct-write/verify/gateway/concurrency/board-file records.
- Comment records are overloaded by magic numbers such as `WIL_FW_CAPABILITIES_MAGIC`, `WIL_FW_CONCURRENCY_MAGIC`, and `WIL_BRD_FILE_MAGIC`, which the loader interprets as structured metadata rather than free text.
- Integration role is shared contract between firmware packaging and `fw_inc.c` parsing/loading logic.
- Risks: all payloads are little-endian and many are flexible-array records, so size validation is mandatory; changes here are effectively firmware-format ABI changes.

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/fw_inc.c`
- Core firmware and board-file parser/loader. It validates file headers and CRCs, parses record streams, extracts metadata, and writes firmware data into device memory.
- Main entry points are `wil_request_firmware()`, `wil_request_board()`, `wil_fw_verify_file_exists()`, plus the internal pipeline `wil_fw_verify()` -> `wil_fw_process()` -> `wil_fw_handle_record()`.
- Important handlers: `fw_handle_comment()` parses capabilities/concurrency/board-file metadata; `fw_handle_data()` / `fw_handle_fill()` / `fw_handle_direct_write()` / `fw_handle_gateway_data{,4}()` perform actual MMIO writes when `load=true`.
- Dependencies include Linux firmware and CRC32 APIs, address validation via `wmi_buffer_block()`, raw MMIO helpers from `main.c`/`fw.c`, and cfg80211 concurrency translation.
- Integration role is early-device bringup: `pcie_bus.c` uses it for parse-only capability discovery, and `main.c` uses it during reset to load firmware and optional board data.
- Risks: metadata comments are partially “best effort” while load records fail hard; board-file loading trusts addresses/max sizes learned from the firmware comment record; gateway operations poll a busy bit with a short timeout and can fail on slow/unexpected hardware state.
- Study notes: the load-vs-parse split is deliberate. Parse-only mode still updates `wil->fw_capabilities`, `wil->fw_version`, board-file info, and iface concurrency.

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/interrupt.c`
- IRQ subsystem for both legacy DMA and enhanced DMA (EDMA), supporting single INTx/MSI and triple-MSI layouts.
- Key pieces are the masking/unmasking helpers, `wil6210_hardirq()` for pseudo-cause dispatch, per-source handlers (`wil6210_irq_rx`, `wil6210_irq_tx`, `wil6210_irq_misc`, plus EDMA variants), and threaded misc handling in `wil6210_irq_misc_thread()`.
- Depends on register layouts in `wil6210.h`, NAPI instances from `netdev.c`, `txrx_ops` selection from `main.c`, WMI receive path, firmware recovery logic, HALP synchronization, and tracepoints.
- Integration role is central event delivery: hard IRQs clear source ICRs, schedule NAPI for TX/RX completion, cache mailbox readiness, and escalate firmware crashes to recovery.
- Risks: ordering is delicate. Pseudo interrupt masking, real-source masking, and threaded misc follow a strict sequence; mistakes can lose interrupts or re-enable too early. `wil->isr_misc` is shared state between hard/threaded contexts.
- Study notes: `wil_configure_interrupt_moderation()` programs legacy DMA thresholds; `wil_configure_interrupt_moderation_edma()` programs EDMA-specific generators. `CONFIG_WIL6210_ISR_COR` flips clear-on-read vs write-1-to-clear semantics.

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/main.c`
- Core driver lifecycle and hardware control: module parameters, safe 32-bit MMIO copy helpers, memory-access gating, disconnect/recovery flows, boot/reset sequencing, firmware loading, VIF restoration, HALP voting, and TX/RX op selection.
- Important configuration knobs: `debug_fw`, `oob_mode`, `no_fw_recovery`, `mtu_max`, `rx_ring_order`, `tx_ring_order`, `bcast_ring_order`, `rx_ring_overflow_thrsh`. Important entry points: `wil_priv_init/deinit()`, `wil_reset()`, `__wil_up()` / `__wil_down()`, `wil_refresh_fw_capabilities()`, `wil_halp_vote/unvote()`.
- Depends heavily on WMI, boot-loader register formats, firmware loader, interrupt subsystem, TX/RX ops (legacy vs EDMA), cfg80211/netdev state, platform ops, and PM helpers.
- Integration role is the main state machine between PCI probe, netdev open/stop, suspend/resume, firmware crash recovery, and multi-VIF connection management.
- Risks: reset mixes mutexes, `mem_lock`, IRQ masking, NAPI state, workqueues, and hardware-version-specific register recipes. Many fields in `wil->status` are used as cross-file synchronization flags, so sequencing bugs are high-impact.
- Study notes: `wil_memcpy_fromio_32()` / `wil_memcpy_toio_32()` explain the driver-wide avoidance of normal `memcpy_*io`; `wil_mem_access_lock()` is the shared guard used by debugfs and other late MMIO paths.

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/netdev.c`
- Owns netdevice/VIF lifecycle and NAPI glue. It allocates the main interface and auxiliary VIFs, registers/unregisters them with cfg80211, and bridges ndo open/stop to shared device up/down.
- Important symbols: `wil_open()`, `wil_stop()`, `wil_vif_alloc()`, `wil_vif_add()/remove()`, `wil_if_alloc()/add()/remove()/free()`, plus RX/TX NAPI pollers for legacy DMA and EDMA.
- Dependencies: `main.c` for `wil_up/down` and disconnect, `txrx.h` handlers, cfg80211/wiphy registration, ethtool ops, and P2P/probe-client work items defined elsewhere.
- Integration role is the network-facing shell around the hardware: it creates `wil->main_ndev`, tracks `wil->vifs[]`, owns `wil->napi_ndev`, and initializes per-VIF timers/work used by connection, scan, and P2P flows.
- Risks: active-interface checks determine whether shared hardware is really started/stopped; VIF removal must null pointers only after cfg80211 teardown and NAPI synchronization to avoid use-after-free on async RX/TX paths.
- Study notes: EDMA and legacy modes only diverge in NAPI poll callbacks here; the rest of netdev lifecycle is mostly common.

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/p2p.c`
- Implements P2P social-channel search and remain-on-channel listen behavior over WMI, with timer/work-based expiration and deferred listen when a scan is already in flight.
- Important symbols: `wil_p2p_search()`, `wil_p2p_listen()`, `wil_p2p_cancel_listen()`, `wil_p2p_stop_discovery()`, `wil_p2p_start_listen()`, and the work handlers for expiration and delayed listen.
- Depends on WMI P2P commands (`wmi_p2p_cfg`, `wmi_start_search`, `wmi_start_listen`, `wmi_stop_discovery`, `wmi_set_ie`, `wmi_set_ssid`), cfg80211 callbacks, `vif->scan_request`, and `wil->radio_wdev`.
- Integration role is the cfg80211 off-channel/P2P control layer for the driver’s main VIF.
- Risks: there are two states for discovery, “pending due to active scan” and “actually started”, both carried in `p2p->discovery_started` plus `pending_listen_wdev`; failure paths must emit the right cfg80211 completion event or userspace will hang.
- Study notes: social scan detection is narrow by design: exactly one channel and HW value `2`.

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/pcie_bus.c`
- PCI transport/probe layer: module params, device detection, BAR mapping, platform-hook setup, DMA-mask negotiation, IRQ bringup, PM notifier registration, and device remove.
- `wil_set_capabilities()` is the key early probe step: it inspects JTAG/chip revision, chooses firmware mappings and names, sets hardware flags like EDMA/reordering/compressed RX status, records assert-code register addresses, and performs parse-only firmware capability extraction.
- Depends on PCI core, runtime/system PM, platform ops, firmware loader, main/reset logic, interface registration, and debugfs.
- Integration role is the top-level driver entry/exit path. It creates `wil6210_priv`, maps CSR space, configures hardware mode, initializes IRQs, performs an initial reset to obtain MAC/capabilities, then registers the wiphy/netdev stack.
- Risks: probe has many rollback stages and side effects; `fw_mapping` is mutated based on hardware revision; MSI fallback behavior depends on platform quirks (`pdev->msi_enabled` used as an “INTx not routed” hint).
- Study notes: Talyn-MB is the branch that forces `use_enhanced_dma_hw`, `use_rx_hw_reordering`, `use_compressed_rx_status`, and `hw_capa_no_flash`.

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/pm.c`
- Power-management policy and runtime-PM wrappers. It decides whether suspend is allowed, implements “radio stays on” vs “radio off” suspend/resume flows, and exposes small runtime PM helpers used elsewhere.
- Important symbols: `wil_can_suspend()`, `wil_suspend()` / `wil_resume()`, `wil_suspend_keep_radio_on()`, `wil_suspend_radio_off()`, `wil_pm_runtime_allow/forbid/get/put()`.
- Depends on status bits, `mem_lock`, VIF iteration, TX/RX idle checks from `txrx_ops`, WMI suspend/resume, platform suspend/resume hooks, queue stop/wake helpers, and `main.c` up/down.
- Integration role is shared between PCI PM callbacks and any path that needs safe on-demand hardware access via runtime PM.
- Risks: suspend correctness is contingent on multiple asynchronous “idle” tests and NAPI synchronization. The keep-radio-on path also temporarily marks the device suspending while allowing existing state to drain, so race handling is subtle.
- Study notes: runtime suspend is intentionally denied for monitor mode, AP-like interfaces, active connect-in-progress, WMI-only firmware, and when platform suspend hooks are absent.

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/pmc.c`
- Implements PMC debug capture buffer allocation, firmware control, and userspace readout.
- `wil_pmc_alloc()` allocates a coherent “p-ring” plus per-descriptor coherent buffers, initializes descriptor ownership/length fields, seeds data buffers with `PCM_DATA_INVALID_DW_VAL | index`, and sends `WMI_PMC_ALLOCATE`. `wil_pmc_free()` optionally sends `WMI_PMC_RELEASE` and frees all DMA memory.
- Depends on DMA coherent APIs, WMI PMC commands, main VIF MID, `struct pmc_ctx` stored in `wil6210_priv`, and debugfs file ops exposed by `debugfs.c`.
- Integration role is purely diagnostic: it feeds `pmccfg`, `pmcdata`, and `pmcring`.
- Risks: temporary DMA-mask downgrade to 32-bit is a hardware workaround; partial allocation cleanup is manual; reading exposes raw coherent buffers without transformation, so userspace must understand the descriptor layout.
- Study notes: `wil_pmc_read()` treats the capture as a flat file over descriptor-sized slots; `wil_pmc_llseek()` clamps seeks to total capture size.

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/pmc.h`
- Small public header for the PMC subsystem.
- Declares the invalid dword marker `PCM_DATA_INVALID_DW_VAL` and prototypes for init/alloc/free/status/read/seek/ring-dump helpers.
- Depends on kernel `struct file`, `struct seq_file`, and `struct wil6210_priv` definitions from other headers.
- Integration role is to let `debugfs.c` call into `pmc.c` without exposing internal PMC structures here.
- Study note: policy and state are intentionally hidden in `struct pmc_ctx`; this header is just the callable surface.

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/rx_reorder.c`
- Software receive reordering and Block Ack control for RX/TX aggregation when hardware reordering is unavailable or not used.
- Important symbols: 12-bit sequence helpers (`seq_less`, `seq_inc`, `seq_sub`), `wil_rx_reorder()`, `wil_rx_bar()`, `wil_tid_ampdu_rx_alloc/free()`, `wil_addba_rx_request()`, `wil_addba_tx_request()`.
- Depends on per-station reorder state (`sta->tid_rx[]`, `tid_rx_lock`), TX/RX op callbacks for extracting reorder metadata and sending BA responses, and network delivery via `wil_netif_rx_any()`.
- Integration role is on the NAPI RX path and the WMI BA negotiation path; it buffers out-of-order MPDUs, drops duplicates/old frames, and advances windows on BAR.
- Risks: the sequence space is only 12 bits, so window arithmetic is easy to mishandle; behavior diverges depending on `use_rx_hw_reordering`; multicast retry dedup has separate bookkeeping from normal reorder state.
- Study notes: `wil_agg_size()` constrains aggregation by both firmware capability and `mtu_max + WIL_MAX_MPDU_OVERHEAD`.

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/trace.c`
- One-purpose tracepoint instantiation unit.
- Defines `CREATE_TRACE_POINTS` and includes `trace.h`, causing the tracepoint declarations there to emit real definitions in exactly one object file.
- Depends on Linux module/trace infrastructure.
- Integration role is build-time: all other files can include `trace.h` without duplicating tracepoint storage.
- Risk/study note: moving `CREATE_TRACE_POINTS` elsewhere or duplicating it would create ODR-style symbol conflicts.

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/trace.h`
- Declares the driver’s tracepoint schema for WMI commands/events, logging, pseudo and per-source IRQs, RX descriptors/status, and TX/TX-status events.
- Important event classes: `wil6210_wmi`, `wil6210_log_event`, `wil6210_irq`; concrete events include `wil6210_wmi_cmd`, `wil6210_wmi_event`, `wil6210_irq_pseudo`, `wil6210_irq_{rx,tx,misc,misc_thread}`, `wil6210_rx`, `wil6210_rx_status`, `wil6210_tx`, `wil6210_tx_done`, `wil6210_tx_status`.
- Depends on tracepoint macros plus descriptor/status accessor helpers from `wil6210.h` and `txrx.h`.
- Integration role is observability for hot paths in IRQ, WMI, and packet processing. When tracing is disabled, stub macros collapse these calls to empty inline functions.
- Risks: trace event payload/format is effectively a tooling ABI for anyone consuming these tracepoints; disabled-tracing stubs reduce overhead but can let trace-only field dependencies rot unnoticed.
