# Chunk Research: chunk_72d71206e1a7_0001

Source path: `sources/coccinelle/demos/demo_rule9/sym53c8xx.c`  
Line range: 1-10008

## Scope

This chunk covers the first 10,008 lines of a legacy Linux `sym53c8xx` SCSI host adapter driver for NCR/Symbios/LSI 53C8xx controllers. The visible range includes the license/header, compatibility wrappers, queue primitives, driver configuration, private memory/DMA allocators, SCSI DMA mapping helpers, controller/target/LUN/CCB data structures, embedded NCR SCRIPTS microcode arrays, script relocation/binding, host attach/init/resource teardown, command queueing, completion handling, reset/abort helpers, transfer negotiation setters, timer handling, and most interrupt/error recovery paths through `ncr_clear_tasks()`.

The file is larger than this chunk: `wc -l` reports 14,738 lines. The chunk ends at the opening comment for task recovery, before the body of `ncr_sir_task_recovery()` and before later negotiation handlers, CCB/LUN allocation helpers, scatter/gather builders, PCI probing, Linux SCSI entry points, procfs support, NVRAM readers, and module template setup.

## APIs And Visible Interfaces

The top-level driver identity is `SCSI_NCR_DRIVER_NAME` with aliases `NAME53C` and `NAME53C8XX`. The chunk includes Linux kernel headers, local `scsi.h`, `hosts.h`, and `sym53c8xx.h`, and defines compatibility types and macros for older kernel versions.

Visible helper APIs include:

- VMS/CAM-style queue primitives over `struct xpt_quehead`: `xpt_que_init`, `xpt_insque`, `xpt_remque`, head/tail insert/remove, `xpt_que_empty`, and `xpt_que_entry`.
- PCI compatibility wrappers around modern `struct pci_dev *` or older encoded bus/device values: `PciBusNumber`, `PciDeviceFn`, `PciVendorId`, `PciDeviceId`, `PciIrqLine`, `pci_get_base_address()`, and `pci_get_base_cookie()`.
- Kernel lock abstraction macros: `NCR_LOCK_DRIVER`, `NCR_LOCK_NCB`, `NCR_LOCK_SCSI_DONE`, and matching unlock/init macros.
- MMIO mapping and delay helpers: `remap_pci_mem()`, `unmap_pci_mem()`, `UDELAY`, and `MDELAY`.
- Private power-of-two memory pool APIs: `m_calloc()`, `m_free()`, `__m_calloc_dma()`, `__m_free_dma()`, and `__vtobus()`, with optional per-PCI-device DMA pools under `SCSI_NCR_DYNAMIC_DMA_MAPPING`.
- SCSI data mapping wrappers: `map_scsi_single_data`, `map_scsi_sg_data`, `unmap_scsi_data`, `sync_scsi_data`, and `scsi_sg_dma_address/len`.

Core driver-private types visible here are `ncr_slot`, `ncr_nvram`, `ncr_device`, `struct tcb`, `struct lcb`, `struct ccb`, `struct ncb`, `struct script`, and `struct scripth`. The driver state is centered on `struct ncb`, while each SCSI command is represented by a `struct ccb` whose first field is a DMA-visible `struct dsb` used directly by the chip SCRIPTS processor.

Important visible internal functions include:

- Setup and attach: `ncr_script_fill()`, `ncr_script_copy_and_bind()`, `ncr_save_initial_setting()`, `ncr_prepare_setting()`, `ncr_attach()`, `ncr_free_resources()`, and `ncr_detach()`.
- Queueing and completion: `ncr_queue_command()`, `ncr_start_next_ccb()`, `ncr_put_start_queue()`, `ncr_complete()`, `ncr_wakeup_done()`, and `ncr_wakeup()`.
- Reset and abort: `ncr_chip_reset()`, `ncr_soft_reset()`, `ncr_start_reset()`, `ncr_reset_scsi_bus()`, `ncr_reset_bus()`, and `ncr_abort_command()`.
- Negotiation and transfer state: `ncr_prepare_nego()`, optional `ncr_ic_nego()`, `ncr_negotiate()`, `ncr_getsync()`, `ncr_get_xfer_info()`, `ncr_set_sync_wide_status()`, `ncr_setsync()`, `ncr_setwide()`, `ncr_setsyncwide()`, and `ncr_setup_tags()`.
- Interrupt and recovery: `ncr_exception()`, `ncr_recover_scsi_int()`, `ncr_int_sto()`, `ncr_int_udc()`, `ncr_int_sbmc()`, `ncr_int_par()`, `ncr_int_ma()`, `ncr_sir_to_redo()`, and `ncr_clear_tasks()`.

Several Linux-facing entry points are only forward-declared or indirectly referenced in this chunk, such as `sym53c8xx_intr()`, `sym53c8xx_timeout()`, and optional `sym53c8xx_proc_info()`. Their definitions are outside this line range.

## Control Flow

Initialization flows from PCI detection data into `ncr_attach()`. That function registers a SCSI host, allocates the `ncb`, start and done queues, target table, SCRIPTS buffers, and at least one CCB; maps controller MMIO and optional on-chip RAM; reads saved register state; resets the chip; prepares runtime settings from chip features, driver setup, and optional NVRAM; relocates the SCRIPTS arrays into controller-visible addresses; patches feature-specific SCRIPTS entries; allocates bad-LUN protection tables; installs the interrupt handler; resets the SCSI bus; starts the timer; and fills the Linux `Scsi_Host` fields.

Command submission is implemented by `ncr_queue_command()`. It rejects the host ID, out-of-range target IDs, and out-of-range LUNs; suppresses NOSCAN probes; shortens reset settle time if needed; obtains a CCB or defers the command to the waiting list; builds IDENTIFY, tag, and negotiation messages; maps/scatters data through `np->scatter`; computes script data pointers for read, write, unknown direction, or no-data commands; fills the CCB's DMA-visible `phys` tables; marks status as `HS_NEGOTIATE` or `HS_BUSY`; and either queues the CCB directly or starts LUN-queued CCBs.

The hardware start queue is a ring of bus addresses. `ncr_put_start_queue()` writes an idle marker at the next slot, uses `MEMORY_BARRIER()`, publishes the CCB bus address, updates `squeueput`, marks the CCB queued, and wakes the SCRIPTS processor with `SIGP`. LUN queueing through `ncr_start_next_ccb()` enforces `queuedepth`, moves CCBs from wait to busy queues, fills task table slots, and then publishes to the start queue.

Completion is split between hardware-visible done queue handling and Linux callbacks. The SCRIPTS code writes DSA values into `dqueue`; `ncr_wakeup_done()` converts each DSA back to a CCB with `ncr_ccb_from_dsa()` and calls `ncr_complete()`. `ncr_complete()` computes residuals, handles extended error bits, maps host/SCSI status into `cmd->result`, allocates or configures LCBs after successful INQUIRY data, grows tag depth after many good completions, frees the CCB, requeues waiting work, unmaps DMA data, and links the command into `np->done_list` for later `scsi_done()` flushing.

Reset and abort paths stop or reset the chip and synchronize with the SCRIPTS processor. `ncr_reset_bus()` starts a bus reset, clears waiting commands with `DID_RESET`, wakes active CCBs with `HS_RESET`, and optionally completes the triggering command. `ncr_abort_command()` first removes commands from the software waiting list, otherwise marks the matching CCB `to_abort`, sets `np->istat_sem = SEM`, wakes SCRIPTS, and returns `SCSI_ABORT_PENDING`.

Interrupt control flow starts in `ncr_exception()`. It first handles `INTF` completions, then unstacks SCSI and DMA interrupt conditions by repeatedly reading `SIST` and `DSTAT`. Normal clean cases dispatch to parity, phase mismatch, programmed interrupt, or single-step handlers. Reset and recoverable abnormal cases dispatch to reset, bus-mode-change, selection-timeout, or unexpected-disconnect handlers. Hard errors log registers and script position with `ncr_log_hard_error()` and generally start a reset.

Phase mismatch handling in `ncr_int_ma()` reconstructs the interrupted MOVE, accounts for DMA/SCSI FIFO residuals, chooses a phase-mismatch context, prepares a replacement table entry, handles wide-residue cases, and restarts SCRIPTS at `dispatch` or a helper. Non-data phase mismatches are treated as target/protocol anomalies and either redirected to dispatcher, negotiation failure, identify resend, or full reset.

`ncr_sir_to_redo()` handles SCSI statuses that require command retry or auto-sense. It can remove queued commands for the same LUN from the start queue, reduce tag depth on `QUEUE FULL`, repair and requeue CCBs, or transform a failed command into an internal REQUEST SENSE operation using the same CCB.

## State And Invariants

The driver maintains several layers of state:

- Global setup: `driver_setup`, optional safe boot setup, optional module parameter `sym53c8xx`, and optional runtime `ncr_debug`.
- Controller state: `struct ncb` stores PCI identity, chip feature flags, register defaults, current SCSI mode, MMIO/IO bases, on-chip RAM addresses, start/done queues, target table, CCB hash/list/free queue, wait/done command lists, timer state, abort/recovery state, and optional integrity-check state.
- Target state: `struct tcb` stores LUN lookup tables, current sync/wide/PPR register values, inquiry capability bytes, negotiation ownership (`nego_cp`), user transfer limits, quirk flags, and reset markers.
- LUN state: `struct lcb` stores reselection task tables, busy/wait CCB queues, tag allocation ring, queue depth, tag limits, queue-full recovery counters, and clear markers.
- CCB state: `struct ccb` binds a Linux `Scsi_Cmnd` to chip-visible selection, message, CDB, sense, data, and phase-mismatch tables; host/SCSI status bytes; negotiation and extended-error state; tag, target, LUN, residual, and restart pointers.

Several invariants are explicit or relied upon:

- `struct dsb` must be the first member of `struct ccb`, because the chip's DSA register points to it.
- `struct lcb.resel_task` must be at offset zero; `ncr_attach()` asserts this when building bad-LUN tables.
- SCRIPTS fragment array sizes in `struct script` and `struct scripth` must match the initializer layout; `ncr_script_fill()` and `ncr_script_copy_and_bind()` assert or log if layout assumptions break.
- DMA-visible allocations are power-of-two aligned and translated to bus addresses by `vtobus()` or per-device `pci_alloc_consistent()` bookkeeping.
- Start queue and done queue entries are two-word ring entries where the second word points to the next entry.
- `DSA_INVALID` is used after recovery to prevent duplicate completion of a stale CCB.
- At most one negotiation CCB per target is allowed through `tp->nego_cp`.
- Tag queue mode switches are deferred until no CCBs are busy for the LUN.

## Dependencies

The chunk depends heavily on legacy Linux kernel SCSI, PCI, timer, interrupt, memory, and IO APIs, including `Scsi_Cmnd`, `Scsi_Device`, `Scsi_Host`, `Scsi_Host_Template`, `scsi_register()`, `scsi_unregister()`, `request_irq()`, `free_irq()`, `request_region()`, `ioremap()`, `pci_alloc_consistent()`, `pci_map_sg()`, `pci_map_page()`, `pci_unmap_*()`, `init_timer()`, `add_timer()`, and kernel logging.

The local header `sym53c8xx.h` is essential. It supplies register definitions, SCRIPTS opcodes/macros such as `SCR_*`, feature bits such as `FE_WIDE`, `FE_ULTRA3`, `FE_DAC`, `FE_NOPM`, chip tables, NVRAM structures, SCSI constants, and driver setup defaults. The chunk also depends on local `scsi.h` and `hosts.h` for the old SCSI midlayer interface.

Hardware dependencies are direct: the code reads and writes NCR/Symbios registers through `INB/INW/INL/OUTB/OUTW/OUTL/OUTL_DSP`, patches on-chip SCRIPTS, manages SCSI bus phases, and relies on chip-specific behavior for 53C810/825/860/875/876/895/895A/896/1010 variants.

Configuration dependencies are substantial. Large parts of behavior are conditional on `LINUX_VERSION_CODE`, `SCSI_NCR_DYNAMIC_DMA_MAPPING`, `SCSI_NCR_NVRAM_SUPPORT`, `SCSI_NCR_INTEGRITY_CHECKING`, `SCSI_NCR_IARB_SUPPORT`, `SCSI_NCR_PCI_MEM_NOT_SUPPORTED`, `SCSI_NCR_PCIQ_*`, architecture macros, and many setup fields inside `driver_setup`.

## Risks And Edge Cases

This is low-level kernel driver code with tight coupling among C structures, DMA addresses, SCRIPTS offsets, and hardware registers. Small layout or relocation changes can corrupt controller-visible state or make recovery paths complete the wrong command.

Several compatibility branches are fragile. In the visible PCI compatibility code, an old-kernel 64-bit branch in `pci_get_base_cookie()` uses `*base |= ...` even though `base` is a scalar, and the pre-2.2 fallback `pci_get_base_cookie(struct pci_dev *pdev, int offset)` calls `pci_get_base_address(dev, ...)` with an undeclared `dev`. These may be unreachable under the intended demo build, but they are visible compile-time hazards for those preprocessor configurations.

The allocator assumes size classes up to `PAGE_SIZE << MEMO_PAGE_ORDER` and uses address XOR buddy calculations; incorrect size arguments on free can corrupt pool lists. The DMA pool also relies on reverse virtual-to-bus hashes, so stale or missing entries make `__vtobus()` return zero.

Interrupt recovery is intentionally heuristic. The comments note uncertainty around stacked interrupts, critical SCRIPTS sections, and whether the chip completed the instruction before `DSP`. The driver resets aggressively when it detects critical-section interruption or hard-to-recover conditions, which protects correctness at the cost of disruption.

Phase mismatch and wide-residue handling are especially risk-prone. `ncr_int_ma()` reconstructs residual byte counts from `DBC`, FIFO registers, current script memory, SCSI phase, and `HF_*` flags; mistakes here affect data residuals and restart addresses.

Queue-full handling rewrites the start queue while the chip is stopped and reduces tag depth based on disconnected CCB count. This depends on `SCRATCHA`, `squeueput`, CCB queue links, and `lp->queuedccbs` staying coherent.

SCSI negotiation state has multiple fallback paths. PPR negotiation may be disabled after message reject or unexpected disconnect, WDTR resets sync agreement, and REQUEST SENSE can force renegotiation to avoid stale wide/sync assumptions.

Many assumptions are hardware- or kernel-version-specific: posted PCI write flushing, interrupt sharing, broken bridge workarounds, C1010/896 errata, on-chip RAM size, 64-bit DMA addressing, SCSI bus mode detection, and timer use as a fallback for broken interrupts.

## Unresolved Cross-Chunk References

The chunk stops at line 10008, immediately before the task-recovery implementation. `ncr_sir_task_recovery()` begins later and is required to understand how `tp->to_reset`, `lp->to_clear`, `cp->to_abort`, `np->abrt_msg`, `np->abrt_sel`, `np->abrt_tbl`, and `ncr_clear_tasks()` are used after `SIR_SCRIPT_STOPPED`, `SIR_TARGET_SELECTED`, and `SIR_ABORT_SENT`.

Several functions are declared or called here but defined after this chunk: `ncr_int_sir()`, `ncr_modify_dp()`, `ncr_compute_residual()`, `ncr_sync_nego()`, `ncr_wide_nego()`, `ncr_ppr_nego()`, `ncr_nego_default()`, `ncr_nego_rejected()`, `ncr_get_ccb()`, `ncr_free_ccb()`, `ncr_alloc_ccb()`, `ncr_ccb_from_dsa()`, `ncr_init_tcb()`, `ncr_alloc_lcb()`, `ncr_setup_lcb()`, `ncr_scatter()`, `ncr_scatter_896R1()`, `ncr_snooptest()`, clock measurement helpers, PCI probe/detect helpers, NVRAM readers, waiting-list helpers, and Linux public entry points.

The SCRIPTS arrays in this chunk contain many programmed interrupt codes whose C-side handling is incomplete without later `ncr_int_sir()` logic. Message parsing, negotiation response validation, task-management messages, data-pointer adjustment, and residual calculation continue outside the visible line range.

The Linux module-facing behavior is not complete in this chunk. `sym53c8xx_detect()`, `sym53c8xx_queue_command()`, `sym53c8xx_reset()`, `sym53c8xx_abort()`, `sym53c8xx_release()`, `sym53c8xx_slave_configure()`, `sym53c8xx_info()`, procfs command parsing, NVRAM bit-banging, and `driver_template` setup are all beyond line 10008.
