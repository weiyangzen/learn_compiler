# Research: sources/coccinelle/demos/demo_rule9/sym53c8xx.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_72d71206e1a7_0001: lines 1-10008
- chunk_d1cfbe42ad81_0002: lines 10009-14738

## Synthesized Findings

### chunk_72d71206e1a7_0001 lines 1-10008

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


### chunk_d1cfbe42ad81_0002 lines 10009-14738

# Chunk Research: chunk_d1cfbe42ad81_0002

Source path: `sources/coccinelle/demos/demo_rule9/sym53c8xx.c`  
Line range: 10009-14738

## Scope

This chunk is the final third of the legacy Linux `sym53c8xx` SCSI host adapter driver. It covers programmed-interrupt recovery for aborted/reset tasks, data pointer modification and residual calculation, SCSI transfer negotiation handlers, CCB/LCB allocation, scatter/gather construction, bus snoop and clock probing, boot/module option parsing, PCI device detection and initialization, Linux SCSI host entry points, waiting-list and procfs helpers, NVRAM bit-banged readers, and final module registration.

The chunk starts inside the task-recovery section, immediately after the prior chunk's `ncr_clear_tasks()` helper. It ends at the module template and `#include "scsi_module.c"`, so there is no later source chunk for this file.

## APIs And Entry Points

- `ncr_sir_task_recovery(np, num)` handles recovery-related programmed interrupts: `SIR_SCRIPT_STOPPED`, `SIR_TARGET_SELECTED`, `SIR_ABORT_SENT`, and `SIR_AUTO_SENSE_DONE`.
- `ncr_evaluate_dp(np, cp, scr, ofs)`, `ncr_modify_dp(np, tp, cp, ofs)`, and `ncr_compute_residual(np, cp)` convert script/data-pointer state into scatter/gather indexes, handle MODIFY DATA POINTER and IGNORE WIDE RESIDUE semantics, and compute command residual bytes.
- `ncr_show_msg()` and `ncr_print_msg()` log SCSI messages in compact hex form.
- Negotiation handlers `ncr_sync_nego()`, `ncr_wide_nego()`, `ncr_ppr_nego()`, `ncr_nego_default()`, and `ncr_nego_rejected()` process SDTR, WDTR, and PPR messages and drive the hardware setting helpers from earlier chunks.
- `ncr_int_sir(np)` is the central C handler for SCRIPTS-generated interrupt numbers. It dispatches task recovery, bad status redo, reselection errors, data overrun/underrun flags, message parsing, negotiation failure, reject handling, and script resume/reject paths.
- CCB and LCB APIs in this chunk are `ncr_get_ccb()`, `ncr_free_ccb()`, `ncr_alloc_ccb()`, `ncr_ccb_from_dsa()`, `ncr_init_tcb()`, `ncr_alloc_lcb()`, and `ncr_setup_lcb()`.
- Scatter/gather APIs are `ncr_scatter_no_sglist()`, `ncr_scatter_896R1()`, and `ncr_scatter()`, using the local `SCATTER_ONE` and `CROSS_16MB` macros.
- Hardware init/probing helpers include `ncr_regtest()`, `ncr_snooptest()`, `ncr_selectclock()`, `ncrgetfreq()`, `ncr_getfreq()`, `ncr_getclock()`, and `ncr_getpciclock()`.
- Linux setup and detect entry points include `sym53c8xx_setup()`, `ncr_print_driver_setup()`, optional `ncr_detect_pqs_pds()`, `sym53c8xx_detect()`, and `sym53c8xx_pci_init()`.
- Linux SCSI host callbacks in the final template are `sym53c8xx_detect`, `sym53c8xx_release`, `sym53c8xx_info`, `sym53c8xx_queue_command`, `sym53c8xx_slave_configure`, `sym53c8xx_abort`, and `sym53c8xx_reset`.
- Procfs support, when compiled in, exposes `sym53c8xx_proc_info()`, read-side `ncr_host_info()`, write-side `ncr_user_command()`, and parsers for keywords, decimal integers, and spaces.
- Optional NVRAM support exposes `ncr_get_nvram()` plus low-level readers for Symbios/Tekram 24C16 and Tekram 93C46 EEPROM formats.

## Control Flow

Task recovery is coordinated with the chip SCRIPTS engine. On `SIR_SCRIPT_STOPPED`, the driver first scans targets and LUNs for `to_reset` or `to_clear`; if none exist, it scans disconnected CCBs with `to_abort`. If a target must be selected, it prepares `np->abrt_sel`, points DSA at the NCB, and jumps the script engine to `sel_for_abort`. If no target is needed, it clears `np->istat_sem`, wakes the chip with `SIGP`, then removes not-yet-started aborting CCBs from the start queue and completes them as `HS_ABORTED`.

When `SIR_TARGET_SELECTED` arrives, the selected target is read from `nc_sdid`. The driver prepares `np->abrt_msg` in priority order: target reset, LUN clear, disconnected task abort, or a bare `M_ABORT` if the task disappeared before selection. The message may be `M_RESET`, `IDENTIFY + M_ABORT`, or `IDENTIFY + tag attributes + M_ABORT_TAG`. After logging, `np->abrt_tbl.size` is endian-converted for script consumption and the script is resumed. `SIR_ABORT_SENT` then interprets the sent message, resets target negotiation state on `M_RESET`, and calls `ncr_clear_tasks()` with target/lun/task selectors. `SIR_AUTO_SENSE_DONE` copies autosense data into the SCSI command sense buffer and recognizes UNIT ATTENTION/reset sense data, but the actual task clearing for that case is disabled under `#if 0`.

Data-pointer handling uses script physical addresses as a compact cursor into `cp->phys.data[]`. `ncr_evaluate_dp()` adjusts through active patch-memory contexts (`pm0_data`, `pm1_data`), translates a script address and signed offset into `dp_sg` and `dp_ofs`, bounds-checks the result against `MAX_SCATTER - cp->segments`, and updates `cp->ext_sg/ext_ofs` when the observed pointer advances. `ncr_modify_dp()` rejects autosense CCBs, evaluates the requested pointer, chooses either a direct script return or a patch-memory context, writes adjusted residual `addr/size`, stores the return script pointer in `nc_temp`, and resumes at `clrack`. Invalid pointers jump to the `msg_bad` script. `ncr_compute_residual()` folds extra-data/odd-byte flags into a residual, detects no-transfer/full-transfer cases, and otherwise sums the untransferred tail from `cp->ext_sg` to `MAX_SCATTER`.

Negotiation flow is message-driven from `ncr_int_sir()`. SDTR, WDTR, and PPR extended messages call specialized handlers that clamp target-requested values to controller, user, target, and protocol limits. If the host is already in `HS_NEGOTIATE`, the message is treated as an answer to a host-initiated negotiation and is either accepted with `ncr_setsync()`, `ncr_setwide()`, or `ncr_setsyncwide()`, or rejected via `msg_bad`. Otherwise the target initiated negotiation; the driver applies the clamped values, builds a response in `np->msgout`, marks `cp->nego_status`, clears the consumed incoming message to `M_NOOP`, and jumps to the response script. PPR has extra Ultra3/double-transition constraints and can force a later renegotiation with `tp->minsync = 0x0A`.

`ncr_int_sir()` is the main programmed-interrupt switch. It handles recovery interrupts by returning through `ncr_sir_task_recovery()`, bad reselection by choosing reset/abort messages, successful message-out by updating `np->lastmsg`, bad SCSI status by calling `ncr_sir_to_redo()`, data anomalies by setting `HF_EXT_ERR` and `cp->xerr_status`, received messages by dispatching extended and single-byte cases, and negotiation failures by falling back to defaults. Most ordinary cases resume the script through `OUTONB_STD()`, while reject paths set DSP to `msg_bad`, `msg_weird`, or `clrack`.

CCB allocation flow draws from `np->free_ccbq`, lazily allocating with `ncr_alloc_ccb()` if empty. `ncr_get_ccb()` either places the CCB in `np->b0_ccbq` when no LCB exists or in the LUN wait queue after assigning a tag from `lp->cb_tags` if tagged queueing is enabled and capacity remains. `ncr_free_ccb()` returns tags and task-table slots, updates busy/queued counters, removes the CCB from its current queue, and puts it back on the free queue. `ncr_alloc_ccb()` allocates DMA-visible storage, hashes the bus address for DSA lookup, initializes fixed script restart fields, links it into `np->ccbc`, and queues it free.

LCB setup is demand-driven after successful target/lun activity and INQUIRY data. `ncr_alloc_lcb()` allocates target LUN pointer tables and hardware LUN tables for nonzero LUNs, initializes queue heads and task tables, and seeds conservative one-command defaults. `ncr_setup_lcb()` trusts INQUIRY capability bits only for suitable SCSI versions/formats, optionally forces sync negotiation from setup, calls `ncr_negotiate()` when sync/wide capabilities change, and allocates per-tag task tables/tag arrays when command queueing is supported.

Scatter/gather construction maps either a single request buffer or a Linux scatterlist to the hardware `scr_tblmove` array from the high end of `cp->phys.data`. The 896 revision-1 path additionally marks `HF_PM_TO_C` when any segment crosses a 16 MB boundary, disabling normal phase-mismatch handling for that erratum. Both scatter paths unmap and fail if mapped segment count exceeds `MAX_SCATTER`.

PCI detection flow allocates a page-sized device table, probes chip IDs in normal or reverse order, enables each PCI device, de-duplicates bus/device/function pairs, initializes `ncr_device` records through `sym53c8xx_pci_init()`, optionally reads NVRAM, then attaches devices in Symbios NVRAM boot order before rescanning remaining devices. PCI initialization reads BARs/config registers, applies exclude lists, matches against `ncr_chip_table`, configures DMA masks, rejects SISL RAID-owned chips, applies architecture and PCI command fixups, adjusts cache-line/latency settings when allowed, and records slot/chip data for later attach.

Linux runtime entry points are thin lock wrappers. `sym53c8xx_queue_command()` initializes command callback/scratch/DMA fields, calls internal `ncr_queue_command()` under the NCB lock, and immediately completes if queueing fails. Interrupt and timer handlers call `ncr_exception()` or `ncr_timeout()` under lock, detach `np->done_list`, then flush callbacks outside the NCB lock. Reset and abort callbacks validate serial numbers when the midlayer provides them, call `ncr_reset_bus()` or `ncr_abort_command()`, detach completions, and flush done callbacks.

Procfs write control parses commands such as `setsync`, `settags`, `setorder`, `setverbose`, `setwide`, `setdebug`, `setflag`, `resetdev`, and `cleardev`. Parsed values are stored in `np->user` and executed by `ncr_usercmd()` under the NCB lock. Procfs read emits a short adapter summary through a manually offset-aware buffer writer.

NVRAM readers bit-bang GPIO registers. `sym_read_S24C16_nvram()` drives I2C-like START/STOP, random address write, repeated START, read mode, byte reads with ACK/NACK, then restores `GPCNTL/GPREG`. Symbios NVRAM validates type, trailer, byte count, and checksum. Tekram reading chooses 24C16 or 93C46 based on chip ID and validates a 16-bit checksum sum of `0x1234`.

## State And Ownership

- `np->abrt_sel`, `np->abrt_msg`, `np->abrt_tbl`, `np->istat_sem`, `np->squeue`, and `np->squeueput` are central task-recovery state shared with SCRIPTS code.
- Target state in `tp` includes negotiation fields (`sval`, `wval`, `uval`, `inq_byte7`, `minsync`, `period`, `widedone`, `ppr_negotiation`), reset/clear flags, LUN pointers, and user constraints.
- LUN state in `lp` includes queue heads, active/wait counts, task-table bus-visible pointers, tag free rings (`cb_tags`, `ia_tag`, `if_tag`), tag activity counters, queue-depth settings, and clear flags.
- CCB state in `cp` includes target/lun/tag ownership, host/scsi status, abort flag, queue state, DSA/bus address, physical script tables, patch-memory contexts, data length, residual/extreme data pointers, SCSI messages, sense buffer, and extra error flags.
- `np->ccbc` owns the linked list of allocated CCBs, while `np->ccbh[]` owns hash buckets for DSA lookup. Individual CCB queue membership moves among free, wait, busy, and special queues through the `xpt_que` helpers.
- Driver setup state is global in `driver_setup`, mutated by boot/module parsing and read by queue-depth selection, PCI fixups, debug output, NVRAM use, feature filtering, and negotiation policy.
- Waiting-list state uses `Scsi_Cmnd::host_scribble` temporarily aliased as `next_wcmd`. `np->waiting_list` owns a simple singly linked FIFO of commands that could not be queued immediately.
- Procfs command state is stored in `np->user`; procfs read state is a transient `struct info_str`.
- NVRAM probing temporarily owns chip register access through requested IO regions or remapped MMIO and restores GPIO state before returning.
- `driver_template` at the end publishes static SCSI host template capabilities: queue count, scatter/gather table size, commands per LUN, max sectors, clustering setting, and highmem IO.

## Dependencies

- This chunk depends heavily on structures, constants, register macros, script labels, and helper prototypes from earlier chunks: `ncb`, `tcb`, `lcb`, `ccb`, `script`, `scripth`, status/message constants, `OUT*`/`IN*` macros, `NCB_SCRIPT_PHYS`, `NCB_SCRIPTH_PHYS`, endian helpers, queue helpers, and DMA allocation/mapping helpers.
- Task recovery calls earlier helpers `ncr_clear_tasks()`, `ncr_complete()`, `ncr_set_sync_wide_status()`, `ncr_negotiate()`, `ncr_ccb_from_dsa()`, and hardware script labels such as `sel_for_abort`, `clrack`, and `msg_bad`.
- Negotiation calls `ncr_getsync()`, `ncr_get_xfer_info()`, `ncr_setsync()`, `ncr_setwide()`, `ncr_setsyncwide()`, and reads/writes message buffers shared with SCRIPTS.
- Runtime Linux entry points depend on the SCSI midlayer types and APIs: `Scsi_Cmnd`, `Scsi_Device`, `Scsi_Host`, `Scsi_Host_Template`, `scsi_adjust_queue_depth()`, `scsi_host_hn_get()`, `scsi_host_put()`, command result encoding, callback completion, and version-dependent reset signatures.
- PCI detection depends on Linux PCI APIs/macros and compatibility wrappers: `pci_present`, `pci_find_device`, `pci_enable_device`, `pci_set_master`, config-space accessors, BAR helpers, region checks, DMA mask setup, and architecture-specific fixups.
- DMA/scatter paths depend on earlier mapping wrappers `map_scsi_single_data()`, `map_scsi_sg_data()`, `unmap_scsi_data()`, `scsi_sg_dma_address()`, and `scsi_sg_dma_len()`.
- Optional compile-time blocks gate substantial behavior: `SCSI_NCR_IARB_SUPPORT`, `SCSI_NCR_PROC_INFO_SUPPORT`, `SCSI_NCR_USER_COMMAND_SUPPORT`, `SCSI_NCR_USER_INFO_SUPPORT`, `SCSI_NCR_NVRAM_SUPPORT`, `SCSI_NCR_PQS_PDS_SUPPORT`, `SCSI_NCR_PCI_FIX_UP_SUPPORT`, `SCSI_NCR_DYNAMIC_DMA_MAPPING`, and platform/kernel-version macros.
- The final module registration depends on the external included `scsi_module.c` wrapper.

## Risks And Edge Cases

- `ncr_sir_task_recovery()` clears `tp->to_reset`, `lp->to_clear`, and `cp->to_abort` before observing message completion because it assumes the recovery message will not fail. A failed or malformed recovery path could lose the software intent.
- `SIR_ABORT_SENT` appears to test `np->abrt_msg[1] == M_ABORT_TAG` and then use `np->abrt_msg[2]` as the task. In `SIR_TARGET_SELECTED`, tagged abort messages are built as `IDENTIFY`, task attribute bytes at indexes 1 and 2, and `M_ABORT_TAG` at index 3. This mismatch is visible in this chunk and needs whole-file/script context to confirm whether the task extraction is dead or buggy.
- Start-queue removal in task recovery relies on `nc_scratcha`, `np->p_squeue`, two-slot queue stepping, and `np->squeueput`. Any script/host disagreement can corrupt queue repair or miss an aborting command.
- `ncr_evaluate_dp()` casts a script address to `int` while calculating the scatter index. On platforms where script physical addresses exceed signed `int` range, this arithmetic is fragile.
- `ncr_modify_dp()` indexes `cp->phys.data[dp_sg-1]` when `dp_ofs != 0`. The preceding evaluator should make `dp_sg` valid for negative offsets, but a boundary-condition error would become an out-of-bounds access.
- Residual calculation is explicitly approximate in error cases. Extra data, SODL underrun, and SWIDE overrun adjust residual with signed increments that may not match actual bytes transferred.
- Message logging in `ncr_show_msg()` prints up to eight bytes for extended messages based on `msg[1]`; if the buffer does not contain the advertised length, logging could read beyond the actual received message area.
- PPR negotiation mutates `tp->minsync`, `tp->period`, and `tp->widedone` on some rejection paths. This is protocol policy embedded in interrupt handling and may cause later negotiation behavior that is hard to reason about without the earlier negotiation-preparation code.
- `ncr_alloc_lcb()` initializes `lp->busyccbs` and `lp->queuedccbs` to 1 even before normal CCB ownership is obvious in this chunk. This likely reserves/represents setup state but needs cross-chunk confirmation.
- `ncr_setup_lcb()` can allocate `lp->tasktbl` and then fail allocating `lp->cb_tags`, leaving `lp->tasktbl` changed from the single-entry table. Cleanup/retry behavior depends on earlier/later resource free logic.
- Scatter/gather code uses `cmd->buffer` for scatterlist access and `cmd->request_buffer` through mapping wrappers for non-SG paths, reflecting old Linux SCSI APIs. Porting to modern kernels would require API changes.
- `process_waiting_list()` mutates the local `sts` across commands. If a requeue attempt fails for one waiting command, subsequent waiting commands inherit the failure status instead of attempting requeue.
- `ncr_user_command()` builds `uc->target = (1 << target)` without checking that `target` is within the bit width of `u_long`.
- `copy_info()` uses `vsprintf()` into an 81-byte stack buffer. The current format strings look bounded by driver fields, but this is structurally unsafe.
- `copy_mem_info()` writes to `info->buffer + info->pos`, not `info->buffer + (info->pos - info->offset)`. Given the offset adjustment, this looks suspicious for paged procfs reads and needs validation against the old procfs API contract.
- NVRAM readers are timing-sensitive bit-banged GPIO code. They restore GPIO state on normal failure paths, but hardware side effects during partially completed EEPROM transactions remain possible.
- `sym_read_Tekram_nvram()` has a `case PCI_DEVICE_ID_NCR_53C875` path that tries 24C16 and falls through to 93C46 if 24C16 fails, which is intentional but easy to misread during maintenance.
- PCI initialization applies hardware config fixups and may write command/status/cache/latency registers. These side effects depend on setup options and platform compile flags.

## Unresolved Cross-Chunk References

- The chunk begins after `ncr_clear_tasks()`, so the exact task-selection semantics used by `SIR_ABORT_SENT` and reset/abort callers require the preceding chunk.
- Internal command queuing and completion are referenced but defined earlier: `ncr_queue_command()`, `ncr_complete()`, `ncr_queue_done_cmd()`, `ncr_flush_done_cmds()`, `ncr_abort_command()`, `ncr_reset_bus()`, `ncr_timeout()`, `ncr_exception()`, `ncr_sir_to_redo()`, `ncr_attach()`, `ncr_detach()`, and `ncr_free_resources()`.
- Hardware script labels used as jump targets or physical pointers are defined earlier in `script0`/`scripth0`; this chunk assumes their behavior for `sel_for_abort`, `sdtr_resp`, `wdtr_resp`, `ppr_resp`, `msg_bad`, `msg_weird`, `clrack`, `resel_go`, `snooptest`, and `snoopend`.
- The definitions of `struct ncb`, `struct tcb`, `struct lcb`, `struct ccb`, `struct ncr_driver_setup`, `ncr_chip`, `ncr_device`, NVRAM structures, and queue primitives are outside this chunk and are needed for full ownership and layout validation.
- The transfer-setting helpers `ncr_getsync()`, `ncr_get_xfer_info()`, `ncr_setsync()`, `ncr_setwide()`, `ncr_setsyncwide()`, `ncr_setup_tags()`, and `ncr_negotiate()` are defined before this range; negotiation correctness depends on their side effects.
- `scsi_module.c` is included after the template and may generate module init/exit glue or additional registrations not visible in this file chunk.

