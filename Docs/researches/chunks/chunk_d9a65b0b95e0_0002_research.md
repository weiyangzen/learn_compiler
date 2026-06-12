# Chunk Research: chunk_d9a65b0b95e0_0002

Source path: `sources/linux/drivers/scsi/aic7xxx/aic79xx_core.c`
Line range: 9381-10724

## Scope

This chunk is the end of sequencer download support plus a diagnostic/configuration block for the Adaptec AIC79xx SCSI driver. It begins inside the final loop of `ahd_loadseq()`, then defines helpers for patch-aware sequencer address resolution and instruction download, sequencer stack probing, register/card-state dumping, SEEPROM and flexport access, and target-mode queue handling guarded by `AHD_TARGET_MODE`.

Several routines in this range are public driver helpers declared in `aic79xx.h`, while others are file-local support routines declared near the top of `aic79xx_core.c`. The final target-mode LUN enable/disable implementation is present but enclosed in `#if NOT_YET`, so it documents intended behavior but is not compiled in this tree.

## APIs And Data Defined

- `ahd_check_patch(struct ahd_softc *ahd, const struct patch **start_patch, u_int start_instr, u_int *skip_addr)` is a static sequencer-loader helper. It walks the generated `patches[]` table, calls each patch predicate, advances the caller's patch cursor, and reports whether the instruction at `start_instr` should be downloaded.
- `ahd_resolve_seqaddr(struct ahd_softc *ahd, u_int address)` is a static address translator for sequencer branch/call targets. It replays patch skipping from instruction 0 to `address` and subtracts skipped instructions so branch targets point at the compacted downloaded image.
- `ahd_download_instr(struct ahd_softc *ahd, u_int instrptr, uint8_t *dconsts)` decodes one generated sequencer instruction from `seqprog`, applies patch-aware branch target resolution, substitutes download constants when the parity bit marks an immediate operand, recomputes odd parity, endian-converts for the sequencer, and writes four bytes to `SEQRAM`.
- `ahd_probe_stack_size(struct ahd_softc *ahd)` writes increasing nonzero patterns through the sequencer `STACK` register and reads them back to infer the usable call stack depth.
- `ahd_print_register(...)` is an exported diagnostic formatting helper used by generated register-print wrappers. It prints a raw register value and decodes bit names from an `ahd_reg_parse_entry_t` table when one is provided.
- `ahd_dump_card_state(struct ahd_softc *ahd)` is an exported diagnostic dump routine used by error paths and OS glue. It pauses the controller when needed, saves/restores mode state, prints mode-independent registers, pending/free SCB lists, completion queues, DFF FIFO state, LQIN bytes, config/CCHAN registers, current SCB fields, CDB bytes, and the sequencer stack.
- `ahd_read_seeprom(...)`, `ahd_write_seeprom(...)`, `ahd_verify_cksum(...)`, `ahd_acquire_seeprom(...)`, and `ahd_release_seeprom(...)` are exported SEEPROM helpers. The read/write routines use controller SEEPROM state-machine registers; `ahd_verify_cksum()` validates `struct seeprom_config`; acquire currently always succeeds and release is a no-op.
- `ahd_wait_seeprom(struct ahd_softc *ahd)` and `ahd_verify_vpd_cksum(struct vpd_config *vpd)` are static support routines. The VPD checksum helper is consumed by `ahd_parse_vpddata()` outside this range.
- `ahd_write_flexport(struct ahd_softc *ahd, u_int addr, u_int value)` and `ahd_read_flexport(struct ahd_softc *ahd, u_int addr, uint8_t *value)` are exported board flexport register accessors. They validate addresses 0-7, arbitrate via `BRDCTL`, and use `BRDDAT`/`BRDSTB`/`BRDRW`.
- Under `AHD_TARGET_MODE`, `ahd_find_tmode_devs(...)` validates and resolves target-mode `tstate`/`lstate` for a CAM CCB, `ahd_handle_en_lun(...)` contains an uncompiled LUN enable/disable implementation, `ahd_update_scsiid(...)` contains uncompiled multi-TID SCSI ID maintenance, `ahd_run_tqinfifo(...)` drains target-command DMA entries, and `ahd_handle_target_cmd(...)` packages one firmware-reported target command into an accept-TIO CCB.

## Control Flow

The sequencer-loader tail continues the loop from the previous chunk. For each generated instruction, it skips disabled patch regions, maps generated critical-section begin/end points into downloaded instruction addresses, calls `ahd_download_instr()`, and increments `downloaded`. After the loop it stores `ahd->num_critical_sections`, copies the compacted critical-section table with `kmemdup(..., GFP_ATOMIC)` if nonempty, disables sequencer RAM load mode by writing `SEQCTL0`, and optionally logs firmware/download configuration when `bootverbose` is set.

Patch control flow is cursor-based. `ahd_check_patch()` assumes the caller passes a monotonically advancing `start_patch`; when a patch predicate returns false, `skip_addr` is set to `start_instr + skip_instr` and the patch cursor jumps by `skip_patch`. If `start_instr` remains below `skip_addr`, the instruction is rejected. `ahd_resolve_seqaddr()` uses the same helper in a replay loop, accumulating the number of skipped instructions before a branch target.

Instruction download has a compact dispatch by sequencer opcode. Branch and call opcodes first resolve `format3.address`, then fall through into the ALU/move handling. ALU/move opcodes use a nonzero generated parity bit as a marker that `immediate` indexes the `dconsts` table, clear parity, then fall through to parity generation. `AIC_OP_ROL` only gets parity generation and output. Unknown opcodes panic.

`ahd_dump_card_state()` has defensive diagnostic flow: pause if necessary, save modes, force SCSI mode for global registers, print queues and SCB state with bounded `AHD_SCB_MAX` loops, inspect each DFF mode, then restore the previous modes and unpause only if this routine paused the card. It also saves the sequencer stack into `ahd->saved_stack[]`, prints it, and pushes entries back in reverse order to preserve hardware stack contents.

SEEPROM reads loop from `start_addr` to `start_addr + count`, program `SEEADR`/`SEECTL`, wait for completion, then read either as a raw byte stream or as host-endian 16-bit words. SEEPROM writes first enable writes, loop through words, and then always issue write-disable before returning the per-write status unless write-disable itself times out. Both routines return `EINVAL` if `count` is zero because their data loops never run.

Flexport access is synchronous and small-address-space. Both read and write assert SCSI mode, panic for `addr > 7`, request board arbitration with `BRDEN`, wait up to roughly two seconds for `FLXARBACK`, and clear `BRDCTL` after the transaction.

Target-mode queue flow is interrupt/reset oriented. `ahd_run_tqinfifo()` syncs the target-command DMA area for CPU reads, repeatedly processes valid `targetcmds[tqinfifonext]`, stops if no accept-TIO resource is available, clears `cmd_valid` after successful processing, resyncs that descriptor for device writes, advances `tqinfifonext`, and lazily mirrors queue position bits into `HS_MAILBOX`. `ahd_handle_target_cmd()` resolves initiator/target/lun, falls back to `ahd->black_hole` for disabled LUNs, removes an accept-TIO from `lstate->accept_tios`, fills tag/CDB/status fields, freezes non-disconnect commands, and completes the CCB with `xpt_done()`.

## State And Data Effects

- Sequencer loading mutates `ahd->num_critical_sections`, `ahd->critical_sections`, sequencer RAM through `SEQRAM`, `SEQCTL0`, and the program counter state inherited from the previous chunk.
- Patch and address resolution depend on generated firmware data: `patches[]`, patch predicate callbacks, `seqprog`, `critical_sections[]`, `download_consts`, and opcode/format unions.
- Diagnostic dumping reads many MMIO and SCB SRAM registers, temporarily changes controller mode, pauses/unpauses the sequencer, changes `SCBPTR` while traversing lists, and preserves/restores the hardware stack and saved mode state.
- SEEPROM and flexport routines directly program controller I/O registers (`SEEADR`, `SEECTL`, `SEEDAT`, `SEESTAT`, `BRDCTL`, `BRDDAT`) and rely on polling loops with microsecond delays.
- `ahd_verify_vpd_cksum()` and `ahd_verify_cksum()` are pure checksum validators over `struct vpd_config` and `struct seeprom_config`; they return 1 for valid, 0 for invalid.
- Target-mode helpers mutate `ahd->flags` (`AHD_TQINFIFO_BLOCKED`), `ahd->tqinfifonext`, target command `cmd_valid`, per-LUN accept-TIO queues, CCB fields, and `ahd->pending_device` for immediate commands. The uncompiled LUN-enable block would also mutate `enabled_targets`, `enabled_luns`, `black_hole`, `TARGID`, `SCSISEQ_TEMPLATE`, `SCSISEQ1`, and initiator/target role flags.

## Dependencies

- Hardware access wrappers and mode helpers from earlier in this file and headers: `ahd_inb/outb/inw/outw/inl/outsb`, `ahd_set_modes`, `ahd_save_modes`, `ahd_restore_modes`, `ahd_pause`, `ahd_unpause`, `ahd_is_paused`, `ahd_flush_device_writes`, `ahd_delay`, and `AHD_ASSERT_MODES`.
- Generated sequencer firmware/register artifacts: `seqprog`, `patches`, `critical_sections`, `NUM_CRITICAL_SECTIONS`, `union ins_formats`, opcode constants, `ahd_reg_parse_entry_t`, and generated `ahd_*_print()` register decoders from `aic79xx_reg.h_shipped`/`aic79xx_reg_print.c_shipped`.
- Core driver state structures from `aic79xx.h`: `struct ahd_softc`, `struct scb`, `struct seeprom_config`, `struct vpd_config`, `struct target_cmd`, `struct ahd_tmode_tstate`, and `struct ahd_tmode_lstate`.
- Kernel and driver utility APIs/macros: `printk`, `panic`, `kmemdup`, `GFP_ATOMIC`, `offsetof`, `memcpy`, `min`, `fallthrough`, `ARRAY_SIZE`, queue macros (`LIST_FOREACH`, `TAILQ_FOREACH`, `SLIST_*`), DMA sync helpers, and endian helpers.
- CAM/SCSI target-mode interfaces under `AHD_TARGET_MODE`: `union ccb`, `struct ccb_accept_tio`, CAM status constants, `xpt_done`, `xpt_create_path`, `xpt_free_path`, `xpt_path_*`, `xpt_print_path`, `ahd_freeze_ccb`, `SIM_CHANNEL`, `SIM_SCSI_ID`, and message/CDB constants.
- External consumers include `ahd_init()`/chip initialization for `ahd_loadseq()` and `ahd_probe_stack_size()`, error and interrupt paths for `ahd_dump_card_state()`, PCI/termination setup for flexport helpers, configuration parsing for checksum helpers, and reset/interrupt handling for `ahd_run_tqinfifo()`.

## Risks And Invariants

- Patch compaction must be consistent between download-time instruction skipping and branch-target resolution. If a patch predicate has side effects or if patch cursors are not traversed in generated order, sequencer branch/call addresses can point into the wrong downloaded instruction.
- `ahd_download_instr()` overloads the generated parity bit as an immediate-substitution marker before recomputing hardware parity. Any change to sequencer assembler output or parity convention must preserve that contract.
- The odd-parity loop covers bits 0-30 and then writes bit 31 via `format1.parity`. Opcode format definitions must keep parity at the expected bit position.
- `ahd_probe_stack_size()` intentionally writes until verification fails. It assumes stack wrap/backfill behavior is benign and that nonzero patterns distinguish real entries from zero-fill behavior.
- `ahd_print_register()` dereferences `cur_column` even when `table == NULL`; callers in generated wrappers pass a valid pointer, but the exported function is not robust to `table == NULL && cur_column == NULL`.
- `ahd_dump_card_state()` is diagnostic but not passive: it pauses the device, changes modes, changes `SCBPTR`, and reads/pushes the sequencer stack. It carefully restores state, but calling it in unstable hardware conditions can still perturb timing.
- SEEPROM and flexport polling loops have fixed iteration counts and can return `ETIMEDOUT`. Callers must handle configuration data being unavailable rather than assuming hardware always responds.
- SEEPROM address/count arithmetic is unchecked for overflow or device size; callers are expected to pass validated ranges.
- Flexport helpers panic on invalid address rather than returning `EINVAL`, so user-controlled or unchecked flexport addresses would be unsafe.
- `ahd_handle_target_cmd()` assumes a non-NULL `lstate` after optional black-hole fallback. If target mode is active without a black-hole or enabled LUN for the command, this path can dereference NULL. The surrounding target-mode enablement contract is therefore critical.
- Much of target-mode LUN lifecycle code is inside `#if NOT_YET`; enabling it later would need review for locking, resource lifetime, and role-transition behavior against the rest of the modern Linux driver.

## Unresolved Cross-Chunk References

- The start of `ahd_loadseq()` is in the previous chunk. That earlier range defines and fills `download_consts`, initializes `cs_table`, `begin_set`, `end_set`, `cur_patch`, `cur_cs`, `downloaded`, and `skip_addr`, and puts the sequencer into `LOADRAM` mode before this chunk's loop tail.
- Generated firmware arrays and patch predicate functions are outside this range, so the exact feature/bug flags that include or exclude sequencer code cannot be validated from this chunk alone.
- `ahd_dumpseq()` and the optional `AHD_DUMP_SEQ` support precede this range; only the downstream download helpers are visible here.
- Callers of `ahd_read_seeprom()`, `ahd_write_seeprom()`, `ahd_verify_cksum()`, and `ahd_acquire_seeprom()` are outside this chunk, so SEEPROM range validation and fallback policy must be checked in initialization/probe code.
- `ahd_parse_vpddata()` outside this chunk uses `ahd_verify_vpd_cksum()`, but this range alone does not show how VPD was read or byte-swapped before validation.
- Target-mode event queuing and notification helpers are defined before this chunk, while the target-mode queue is invoked from interrupt and reset paths outside this range. Full target-mode correctness depends on those callers and on whether `AHD_TARGET_MODE` is enabled in the build.
- The file ends at line 10724 with `#endif` for `AHD_TARGET_MODE`; there is no later code in this source file for additional cleanup or postamble behavior.
