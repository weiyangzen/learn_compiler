## `sources/bpf-next/drivers/scsi/aacraid/commsup.c`
- Purpose: core host/adapter communication layer for `aacraid`; manages FIB DMA backing, free-list allocation, queue entry setup, synchronous/asynchronous send paths, adapter-originated event handling, reset flow, host scans, and the long-lived command thread.
- Important symbols: `fib_map_alloc()`, `aac_fib_setup()`, `aac_fib_alloc[_tag]()/free()/init()`, `aac_queue_get()`, `aac_fib_send()`, `aac_hba_send()`, `aac_handle_aif()`, `aac_handle_sa_aif()`, `_aac_reset_adapter()`, `aac_reset_adapter()`, `aac_scan_host()`, `aac_command_thread()`, `aac_acquire_irq()/aac_free_irq()`.
- Dependencies: heavy use of `struct aac_dev`, `struct fib`, `struct hw_fib`, queue headers, adapter op indirection from `aacraid.h`, Linux DMA/PCI APIs, SCSI device lookup/rescan/add/remove APIs, completions, workqueues, and kthreads.
- Integration role: this is the transport-independent middle layer between SCSI/management callers and hardware-specific backends (`rx.c`, `sa.c`, `src.c`); it also converts firmware AIF notifications into Linux SCSI topology changes and coordinates full adapter reset/restart.
- Risks and study notes: multiple lock/completion races are explicit (`fib_lock`, `manage_lock`, `event_lock`, `sync_lock`); `aac_queue_get()` busy-waits if queues stay full; reset tears down and recreates DMA, IRQ, queue, and container state in one path; AIF handling is heuristic and timeout-based (`AIF_SNIFF_TIMEOUT`); host-time send uses a 32-bit seconds payload in `aac_send_hosttime()` and comments note Y2106 overflow.

## `sources/bpf-next/drivers/scsi/aacraid/dpcsup.c`
- Purpose: deferred/interrupt-side completion handling for normal command and response queues, plus SRC-style AIF retrieval and dispatch.
- Important symbols: `aac_response_normal()`, `aac_command_normal()`, `aac_aif_callback()`, and `aac_intr_normal()`; together they convert queue entries or RRQ handles back into `fib` objects and finish them.
- Dependencies: queue access helpers from `commsup.c`, global FIB counters in `aac_config`, callback conventions on `fib->callback`, and hardware IRQ frontends that call into these routines.
- Integration role: this file is the common completion engine used by legacy queue-driven interrupt paths and newer direct-handle interrupt paths; it is where async callbacks, sync waiters, AIF queuing, and timeout-marked FIB cleanup converge.
- Risks: callback paths may free the FIB immediately, so post-callback access is unsafe and called out in comments; timed-out FIBs are specially drained; `management_fib_count` decrements happen here for waited/native completions; `aac_command_normal()` may fall back to a stack `fibctx` when allocation fails, which changes behavior to immediate adapter completion instead of queued thread handling.
- Study notes: compare `aac_response_normal()` with `aac_intr_normal()` to see the same completion semantics expressed through two transport styles: ring-queue response entries versus direct firmware handles/fast-response bits.

## `sources/bpf-next/drivers/scsi/aacraid/linit.c`
- Purpose: top-level Linux driver entry for `aacraid`; defines PCI matching, per-board identity/quirks, SCSI host template, sysfs/chardev interfaces, probe/remove/shutdown, PM, PCI error recovery, and SCSI error-handling callbacks.
- Important symbols: `aac_pci_tbl`, `aac_drivers`, `aac_driver_template`, `aac_probe_one()`, `aac_remove_one()`, `__aac_shutdown()`, `aac_acquire_resources()/aac_release_resources()`, `aac_sdev_configure()`, `aac_change_queue_depth()`, `aac_eh_abort()/dev_reset()/target_reset()/bus_reset()/host_reset()`.
- Dependencies: all hardware init entry points (`aac_rx_init`, `aac_rkt_init`, `aac_sa_init`, `aac_nark_init`, `aac_src_init`, `aac_srcv_init`), SCSI midlayer APIs, PCI PM/ERS hooks, and the shared adapter metadata populated by other files.
- Integration role: binds PCI devices to a `Scsi_Host` and `struct aac_dev`, chooses the hardware backend via `driver_data` indexing into `aac_drivers`, exposes management interfaces, and coordinates teardown/recovery across normal remove, suspend/resume, and PCI error paths.
- Risks and study notes: PCI ID table order is explicitly significant; resource teardown is repeated across several paths and must stay consistent; queue-depth logic mixes firmware-reported device classes with host-wide heuristics; EH paths linearly scan `aac->fibs` and key off `callback_data`/flags, so ownership conventions matter; sysfs reset funnels into `aac_reset_adapter()`, making reset semantics visible to userspace.

## `sources/bpf-next/drivers/scsi/aacraid/nark.c`
- Purpose: hardware shim for NEMER/ARK split-BAR adapters.
- Important symbols: `aac_nark_ioremap()` and `aac_nark_init()`.
- Dependencies: `struct rx_registers`, BAR layout assumptions from PCI config space, RX communication selection via `aac_rx_select_comm()`, and common RX initialization via `_aac_rx_init()`.
- Integration role: provides only the hardware-specific mapping strategy, then reuses the RX-family transport/initialization stack unchanged.
- Risks: mapping assumes BAR0/BAR1 form a 64-bit register window and BAR2 is the main memory window; unmap order is manual and split across `dev->regs.rx` and `dev->base`.
- Study notes: this file is intentionally thin; it is best read as a board-specific adapter-op override layer on top of `rx.c`.

## `sources/bpf-next/drivers/scsi/aacraid/rkt.c`
- Purpose: Rocket/Drawbridge variant wrapper over RX transport, mainly to enforce a lower firmware command-capacity limit in message mode.
- Important symbols: `AAC_NUM_IO_FIB_RKT`, `aac_rkt_select_comm()`, `aac_rkt_ioremap()`, `aac_rkt_init()`.
- Dependencies: RX helpers `aac_rx_select_comm()` and `_aac_rx_init()`, plus `init->r7.max_io_commands` and host `can_queue` state.
- Integration role: specializes RX-family startup for Rocket controllers without duplicating the rest of the transport implementation.
- Risks: the comment admits the queue-limit correction can happen after FIB setup already occurred; it reduces future command issue depth but may not fully undo an earlier oversized configuration.
- Study notes: if researching queue sizing bugs, this file matters because it is the one place that force-clamps the negotiated command budget to `246 - AAC_NUM_MGT_FIB`.

## `sources/bpf-next/drivers/scsi/aacraid/rx.c`
- Purpose: transport/backend for legacy RX/i960-style controllers, covering interrupt handling, mailbox-based synchronous commands, doorbell notifications, health checks, FIB submission, and adapter bootstrap/restart.
- Important symbols: `aac_rx_intr_producer()`, `aac_rx_intr_message()`, `rx_sync_cmd()`, `aac_rx_notify_adapter()`, `aac_rx_start_adapter()`, `aac_rx_check_health()`, `aac_rx_deliver_producer()`, `aac_rx_deliver_message()`, `aac_rx_select_comm()`, `_aac_rx_init()`, `aac_rx_init()`.
- Dependencies: RX MMIO register macros, common queue/DPC helpers, `aac_init_adapter()`, MSI enable/disable, and global tunables like `startup_timeout`, `aac_msi`, and `aac_commit`.
- Integration role: installs the `a_ops` function table for RX-family boards and provides both supported communication models: producer/consumer queue mode and message queue mode.
- Risks: several long polling loops can stall for seconds or minutes; restart logic has special cases for panic and alternate reset return codes (`0x3803000F`); request IRQ happens inside transport init rather than common code; `aac_rx_deliver_message()` spins on inbound queue availability up to a very large retry count.
- Study notes: the key conceptual split is `AAC_COMM_PRODUCER` versus `AAC_COMM_MESSAGE`; many upper-layer behaviors stay the same, but completion routing and FIB delivery mechanics change completely.

## `sources/bpf-next/drivers/scsi/aacraid/sa.c`
- Purpose: transport/backend for SA/ARM-based controllers using SA doorbells and mailboxes.
- Important symbols: `aac_sa_intr()`, `aac_sa_disable_interrupt()`, `aac_sa_enable_interrupt()`, `aac_sa_notify_adapter()`, `sa_sync_cmd()`, `aac_sa_start_adapter()`, `aac_sa_check_health()`, `aac_sa_ioremap()`, `aac_sa_init()`.
- Dependencies: SA-specific register macros, common queue handlers (`aac_command_normal`, `aac_response_normal`), shared producer submission path `aac_rx_deliver_producer()`, and `aac_init_adapter()`.
- Integration role: defines the `a_ops` table for Mustang/SA boards and plugs them into the same common FIB/queue infrastructure used elsewhere.
- Risks: `aac_sa_restart_adapter()` is a stub returning `-EINVAL`, so higher-level reset support is effectively absent here; init waits for firmware boot but does not negotiate alternate comm styles; IRQ delivery is single-path and legacy-only.
- Study notes: unlike RX/SRC, this backend is comparatively simple and is mostly valuable as a contrast case for older mailbox/doorbell firmware designs.

## `sources/bpf-next/drivers/scsi/aacraid/src.c`
- Purpose: transport/backend for PMC SRC/SRCv controllers, including MSI/MSI-X and INTx interrupt modes, RRQ-based completions, multi-vector routing, native HBA submission, sync command handling, and soft/IOP reset logic.
- Important symbols: `aac_src_intr_message()`, `src_sync_cmd()`, `aac_src_start_adapter()`, `aac_src_deliver_message()`, `aac_src_restart_adapter()`, `aac_src_init()`, `aac_srcv_init()`, `aac_src_soft_reset()`, `aac_src_access_devreg()`, `aac_src_get_sync_status()`.
- Dependencies: SRC MMIO windows/BAR layouts, RRQ arrays and vector accounting in `struct aac_dev`, native HBA request formats, firmware option bits from supplement adapter info, and common interrupt/completion code in `dpcsup.c`/`commsup.c`.
- Integration role: this is the most feature-rich backend and the only one in this subset that fully handles message types 1/2/3, firmware-managed AIFs for both ARC and SA firmware, and multi-queue completion steering.
- Risks: interrupt-mode state can flip dynamically (`msi_enabled`, INTx fallback, sync-bit/AIF-bit clearing); request handles and TMF IDs are overloaded with vector bits in the upper 16 bits; reset code can issue `DROP_IO`, force INTx, clear OMR, and perform hardware soft reset depending on firmware state; init also has flash-update wait logic and special handling for `sa_firmware`.
- Study notes: read `aac_src_init()` and `aac_srcv_init()` together; they share the model but differ in BAR layout, supported comm type (`TYPE1` vs `TYPE2/3`), reset strategy, and how MSI-X/vectorized completion becomes active.
