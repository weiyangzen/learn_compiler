## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/core.h`
- Purpose: central ath6kl driver interface/state header. It defines firmware naming/version constants, runtime state machines, per-vif/per-station/per-device data structures, aggregation state, key material containers, and most exported core entry points.
- Important symbols/configuration: firmware IE/capability enums (`ath6kl_fw_ie_type`, `ath6kl_fw_capability`), hardware/firmware path constants for AR6003/AR6004 revisions, queue/buffer sizing (`ATH6KL_BUFFER_SIZE`, `MAX_COOKIE_NUM`, `ATH6KL_VIF_MAX`), device/vif flags, power states, recovery enums, timeout constants (`WMI_TIMEOUT`, disconnect/listen/bmiss values).
- ABI/protocol-relevant structs: `ath6kl_fw_ie` is a tagged firmware blob element with little-endian header; `ath6kl`, `ath6kl_vif`, `ath6kl_sta`, `ath6kl_cookie`, `target_stats`, `ath6kl_mbox_info`, and aggregation structs are the main in-memory contracts shared across core/HTC/HIF/WMI layers.
- Dependencies: Linux net/cfg80211/firmware APIs plus ath6kl-local protocol headers `htc.h`, `wmi.h`, `bmi.h`, `target.h`. Many fields directly reference HTC endpoint IDs, WMI message structs, and target register layout.
- Integration role: every other file here hangs off `struct ath6kl`; `hif_ops` and `htc_ops` are injected into it, firmware loading parameters live in `ar->hw`, debug/recovery state is embedded, and inline helpers (`ath6kl_priv`, `ath6kl_get_hi_item_addr`) bridge netdev/target address translation into the rest of the stack.
- Risks: very large shared state object with many lock domains (`lock`, `list_lock`, per-vif/per-sta locks, waitqueue/semaphore) makes lifecycle and concurrency bugs easy; firmware capability bits and hardware revision constants are tightly coupled to external blobs; several arrays are fixed-size and revision-sensitive.
- Study notes: map `struct ath6kl` first, then follow the function prototypes into HIF, HTC, WMI, and recovery code. The firmware path/version tables and capability bitmap are the key to understanding hardware-specific behavior.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/debug.c`
- Purpose: logging, trace emission, target stats retrieval, and debugfs tooling for runtime inspection and control.
- Important symbols/configuration: `ath6kl_printk/info/err/warn`, `ath6kl_read_tgt_stats`, firmware log queueing (`ath6kl_debug_fwlog_event`), debugfs file handlers for stats/fwlog/register access/roaming/QoS/power parameters, and `CONFIG_ATH6KL_DEBUG` gating most of the file.
- Dependencies: uses `core.h` state, `debug.h` masks/tracing API, `target.h`, WMI command helpers (for stats, roam, keepalive, debug module config, QoS, power settings), debugfs, SKB queues, completions, and kernel string parsing helpers.
- Integration role: exposes a user/kernel control surface through debugfs under the wiphy debugfs directory; also receives firmware-originated roam table and fwlog events asynchronously and wakes waiters through `event_wq` and completions.
- Risks: debugfs register write/read paths can poke raw target memory/registers; several read paths allocate buffers proportional to user `count`; fwlog single-open enforcement is only a boolean flag without explicit locking; many operations block on firmware responses with `WMI_TIMEOUT`.
- ABI/protocol-relevant details: fwlog records are stored as fixed-size slots with little-endian timestamp/length headers; roam-table validation uses `struct_size()` against a WMI-defined packed payload; register dump addresses are translated with `TARG_VTOP`.
- Study notes: the debugfs handlers show which WMI commands exist and how the driver waits for asynchronous firmware replies. `ath6kl_read_tgt_stats` and roam-table retrieval are good examples of the semaphore + flag + waitqueue pattern used across the driver.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/debug.h`
- Purpose: public debug/logging interface and compile-time stubs.
- Important symbols/configuration: `enum ATH6K_DEBUG_MASK` bit assignments, exported logging prototypes, `enum ath6kl_war`, and `CONFIG_ATH6KL_DEBUG` split between real implementations and inline no-op stubs.
- Dependencies: includes `hif.h` and `trace.h`, so debug consumers can refer to HIF register/IRQ structs and tracing hooks.
- Integration role: gives every subsystem a uniform logging/tracing API while allowing the full debug feature set to compile out cleanly.
- Risks: debug mask values are a de facto interface for tracing/debugfs users; if masks drift, existing logging expectations break silently.
- Study notes: this file is the top-level map for what kinds of instrumentation exist in ath6kl. The stub section is also important because many call sites are unconditional.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/hif-ops.h`
- Purpose: thin inline wrappers around `struct ath6kl_hif_ops`.
- Important symbols/configuration: wrappers for sync/async register/data I/O, IRQ control, scatter support, suspend/resume, BMI/diagnostic access, power control, and pipe-mode send/mapping helpers.
- Dependencies: `hif.h` for the ops table and request flags, `debug.h` for per-call tracing.
- Integration role: normalizes all HIF backend calls behind `ar->hif_ops` while adding consistent debug logging. Higher layers call these wrappers instead of backend methods directly.
- Risks: wrappers assume `ar->hif_ops` and all required function pointers are valid; there is no local null checking. Logging includes raw buffer pointers and request flags, which is useful for traceability but can be noisy.
- Study notes: treat this file as the stable call surface between generic HIF/HTC logic and transport-specific SDIO/USB implementations.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/hif.c`
- Purpose: transport-independent HIF control logic for mailbox interrupt handling, scatter request submission, firmware-crash dump extraction, and device interrupt masking/unmasking/setup.
- Important symbols/configuration: `ath6kl_hif_rw_comp_handler`, `ath6kl_hif_poll_mboxmsg_rx`, `ath6kl_hif_rx_control`, `ath6kl_hif_submit_scat_req`, `ath6kl_hif_intr_bh_handler`, interrupt enable/disable helpers, and crash dump path `ath6kl_hif_dump_fw_crash`.
- Dependencies: relies on `hif-ops.h` wrappers for actual bus I/O, `core.h` for target-type/address translation and recovery hooks, `target.h` for register macros, `trace.h`, and HTC via `ath6kl_htc_rxmsg_pending_handler`.
- Integration role: this is the bridge between raw host-interface interrupts/registers and HTC-level packet handling. It reads the target IRQ status table, dispatches mailbox/CPU/error/counter interrupts, and coordinates target crash recovery.
- ABI/protocol-relevant details: register access layout assumes `struct ath6kl_irq_proc_registers` memory layout from `hif.h`; crash dump discovery reads the host-interest failure-state pointer and then dumps 60 32-bit values via diagnostic reads.
- Risks: interrupt handling mixes locking, synchronous bus access, and firmware state assumptions; polling loops and `mdelay()` are latency-sensitive; scatter path may need bounce-buffer copying for virtual scatter mode; crash handling depends on target memory pointers being valid.
- Study notes: follow `proc_pending_irqs()` first; it is the main control loop. Then read `ath6kl_hif_submit_scat_req()` to understand how HTC bundling turns into HIF scatter transfers.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/hif.h`
- Purpose: HIF protocol/configuration header defining request modes, mailbox address map, scatter request structures, IRQ register layouts, and the HIF backend ops table.
- Important symbols/configuration: request bitfields (`HIF_READ/WRITE`, sync/async, byte/block, fixed/incremental), precomposed request macros (`HIF_WR_ASYNC_BLOCK_INC`, etc.), mailbox/GMBOX constants, scatter limits, communication timeout, `struct ath6kl_hif_ops`.
- ABI/binary-tooling-relevant structs: packed register blocks `ath6kl_irq_proc_registers` and `ath6kl_irq_enable_reg`; `hif_scatter_req` with flexible array `scat_list[]`; `bus_request` queue element.
- Dependencies: includes `common.h`, `core.h`, and Linux scatterlist support.
- Integration role: defines the contract transport backends must satisfy and the exact flag vocabulary used by generic HIF/HTC code when issuing reads, writes, BMI accesses, suspend/resume, and pipe operations.
- Risks: many constants are hardware-address/layout sensitive; packed register structs and request-flag combinations must match device expectations exactly; scatter request lifetime is split across HIF and HTC layers.
- Study notes: this file is the authoritative description of ath6kl’s low-level bus transaction model. The request macro combinations are used everywhere else and are worth memorizing.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/htc-ops.h`
- Purpose: thin inline wrappers around `struct ath6kl_htc_ops`.
- Important symbols/configuration: wrappers for create/start/wait/connect/tx/stop/cleanup, flush helpers, activity updates, RX buffer management, credit setup, and pipe-mode completion callbacks.
- Dependencies: `htc.h` for types and ops signatures, `debug.h` only indirectly through included types.
- Integration role: makes HTC backend selection (`mbox` vs `pipe`) transparent to callers via `ar->htc_ops`.
- Risks: like `hif-ops.h`, assumes a fully populated ops table; missing backend methods would fail at runtime.
- Study notes: useful mainly as a dispatch map showing what the generic core expects HTC implementations to provide.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/htc.h`
- Purpose: shared HTC protocol header. It defines on-wire frame/message formats, service/endpoint IDs, packet metadata, callback interfaces, credit distribution structures, endpoint runtime state, and the HTC backend ops table.
- Important symbols/configuration: HTC header flags, message IDs (`READY`, `CONN_SVC`, `SETUP_COMPLETE`), service IDs for WMI control/data ACs, endpoint IDs, bundling limits, credit distribution reasons, packet flags, control buffer counts.
- ABI/protocol-relevant structs: packed on-wire headers/messages (`htc_frame_hdr`, `htc_ready_msg`, `htc_conn_service_msg`, `htc_conn_service_resp`, trailer record structs); runtime packet container `htc_packet`; callback/connection structs; `htc_endpoint`, `htc_target`, credit/state structs.
- Dependencies: only `common.h` directly, but this file is consumed by core/HIF/debug/HTC backends.
- Integration role: central contract between ath6kl core and both HTC implementations. It binds WMI service channels to endpoint scheduling, TX/RX completion APIs, and credit/accounting behavior.
- Risks: packed/aligned wire structs are highly sensitive to layout changes; buffer pointer conventions in `htc_packet` differ between TX and RX and are easy to misuse; queue depth helper is O(n) and appears in hot paths.
- Study notes: start with `htc_frame_hdr`, `htc_packet`, `htc_endpoint`, and `htc_target`. Those four explain most of the data/control flow in `htc_mbox.c` and `htc_pipe.c`.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/htc_mbox.c`
- Purpose: mailbox-mode HTC implementation, including target handshake, service connection, credit-based TX scheduling, send/receive bundling, trailer parsing, control-buffer management, and stop/reset/cleanup logic.
- Important symbols/configuration: credit algorithms (`ath6kl_credit_*`), bundling thresholds and setup (`htc_setup_msg_bndl`, `ath6kl_htc_tx_bundle`, `ath6kl_htc_rx_bundle`), control-message flow (`htc_wait_for_ctrl_msg`, `htc_setup_tx_complete`, `ath6kl_htc_mbox_conn_service`), and RX pending handler `ath6kl_htc_rxmsg_pending_handler`.
- Dependencies: sits on top of HIF mailbox/scatter primitives from `hif.h`/`hif-ops.h`, uses `core.h` for sizes and endpoint mapping, and emits trace/debug events.
- Integration role: this is the full HTC engine for mailbox transports. It owns the endpoint queues, credit accounting, interrupt-driven RX fetch path, and synchronous startup handshake used before normal traffic begins.
- ABI/protocol-relevant details: consumes and produces the packed HTC wire messages from `htc.h`; trailer parsing handles credit reports and lookahead records; TX prep writes HTC headers in-place and may realign payload buffers before DMA.
- Risks: heavy pointer arithmetic and in-place header prepend/remove logic; multiple lock domains (`htc_lock`, `rx_lock`, `tx_lock`) protect overlapping lifecycles; credit redistribution policy is subtle and priority-sensitive; RX bundle/lookahead logic is correctness-critical.
- Study notes: read in this order: `ath6kl_htc_mbox_wait_target()`, `ath6kl_htc_mbox_conn_service()`, TX queueing (`ath6kl_htc_tx_from_queue()`), RX path (`ath6kl_htc_rxmsg_pending_handler()`), then stop/reset. This file is the highest-value target for understanding ath6kl data movement.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/htc_pipe.c`
- Purpose: pipe-mode HTC implementation, used for transports that pass `sk_buff`s through HIF instead of mailbox reads/writes.
- Important symbols/configuration: TX queue drain path (`htc_try_send`, `htc_issue_packets`), control-packet allocation/handshake, pipe credit assignment (`htc_setup_target_buffer_assignments`), TX completion lookup (`htc_lookup_tx_packet`), RX completion path `ath6kl_htc_pipe_rx_complete`, and endpoint reset/flush helpers.
- Dependencies: `core.h`, `debug.h`, `hif-ops.h`; it depends on HIF pipe send/default/map/free-queue APIs and shares HTC message structs from `htc.h`.
- Integration role: alternative HTC backend selected via `ath6kl_htc_pipe_attach()`. It reuses the generic `htc_target`/`htc_endpoint` model but maps traffic onto UL/DL pipes and `sk_buff`-based completions instead of mailbox fetch loops.
- ABI/protocol-relevant details: still prepends/parses the same packed HTC frame header; control responses are copied into a fixed local buffer; credit reports are parsed only from trailers, not via mailbox lookahead machinery.
- Risks: TX completion depends on matching completed `skb` objects against a lookup queue; control-response handling uses polling and a single shared response buffer; several paths are TODO/minimal compared with mailbox mode (`activity_changed`, `credit_setup`, `htc_config_target_hif_pipe`).
- Study notes: compare this file directly against `htc_mbox.c` to see which behaviors are transport-generic versus mailbox-specific. The major conceptual difference is that HIF owns packet movement here, while mailbox mode explicitly fetches frames and bundles.
