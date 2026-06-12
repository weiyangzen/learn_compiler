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
