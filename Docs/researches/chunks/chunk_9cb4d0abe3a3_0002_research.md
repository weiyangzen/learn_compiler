# Chunk Research: chunk_9cb4d0abe3a3_0002

Source path: `sources/linux/drivers/scsi/scsi_debug.c`  
Line range: 8970-9701

## Scope

This chunk covers the tail of host removal bookkeeping, runtime queue-depth adjustment, command timeout/failure injection hooks, device-not-ready handling, blk-mq queue mapping and polling, reserved abort command processing, the main `queuecommand` dispatcher, per-command private initialization, the `scsi_host_template`, and pseudo-bus probe/remove binding for the `scsi_debug` pseudo low-level driver.

## APIs And Entry Points

- `sdebug_change_qdepth(struct scsi_device *sdev, int qdepth)` is the host-template `.change_queue_depth` hook. It validates `sdev->hostdata`, blocks all scsi_debug queues under `sdebug_host_list_mutex`, clamps queue depth to `[1, SDEBUG_CANQUEUE]`, calls `scsi_change_queue_depth()` when needed, unblocks queues, optionally logs, and returns the resulting queue depth.
- `fake_timeout(struct scsi_cmnd *scp)` implements global every-Nth command timeout injection. Depending on `sdebug_opts`, it can time out all eligible commands or only medium-access commands via `scsi_medium_access_command()`.
- `resp_not_ready(struct scsi_cmnd *scp, struct sdebug_dev_info *devip)` builds NOT READY sense responses for stopped or initially becoming-ready devices. For `TEST_UNIT_READY` while `devip->stopped == 2`, it reports remaining milliseconds through `scsi_set_sense_information()`.
- `sdebug_map_queues(struct Scsi_Host *shost)` is the host-template `.map_queues` hook. It partitions blk-mq queue maps into default and poll queues and calls `blk_mq_map_queues()` for each non-empty map.
- `sdebug_blk_mq_poll_iter()` and `sdebug_blk_mq_poll()` implement the host-template `.mq_poll` path. They scan busy tags in a tag set, find polled commands whose completion timestamp has arrived, and complete them with `scsi_done()`.
- `sdebug_timeout_cmd()`, `sdebug_fail_queue_cmd()`, and `sdebug_fail_cmd()` inspect per-device debugfs-configured error injection rules in `devip->inject_err_list`.
- `scsi_debug_abort_cmd()` handles an internal reserved abort request by locating a command by unique blk-mq tag and attempting to stop its deferred completion.
- `scsi_debug_process_reserved_command()` is the host-template `.queue_reserved_command` hook and currently dispatches only `SCSI_DEBUG_ABORT_CMD`.
- `scsi_debug_queuecommand(struct Scsi_Host *shost, struct scsi_cmnd *scp)` is the main `.queuecommand` hook. It validates the LUN, resolves opcode metadata, applies injection and device-state checks, selects a response function, and delegates completion scheduling to `schedule_resp()`.
- `sdebug_init_cmd_priv()` initializes per-command private state for ordinary requests: a spinlock, high-resolution timer, and work item. It skips reserved requests because their private area is interpreted as `struct sdebug_internal_cmd`.
- `sdebug_driver_template` wires scsi_debug into the SCSI mid-layer with hooks for proc info, device lifecycle, command queueing, reserved commands, queue mapping, polling, error handling, queue limits, protection metadata, and target lifecycle.
- `sdebug_driver_probe(struct device *dev)` allocates and configures a `Scsi_Host`, sets queue/protection parameters from module globals, adds it to the SCSI core, and scans it.
- `sdebug_driver_remove(struct device *dev)` removes the SCSI host, frees all `sdebug_dev_info` objects on the host list, and drops the host reference.
- `pseudo_lld_bus` binds the pseudo bus `.probe` and `.remove` methods to the scsi_debug driver.

## Control Flow

Queue-depth changes are serialized with `sdebug_host_list_mutex` and `block_unblock_all_queues()`, then reflected through the SCSI mid-layer via `scsi_change_queue_depth()`.

The main command path starts in `scsi_debug_queuecommand()`. It clears residual count, increments statistics and decides whether this command is selected for injection, optionally logs the CDB, handles immediate host-busy injection, rejects out-of-range LUNs except the REPORT LUNS well-known LUN, maps the opcode through `opcode_ind_arr` and `opcode_info_arr`, and lazily builds `sdebug_dev_info` if `sdev->hostdata` is missing. It then applies, in order, debugfs timeout injection, debugfs queuecommand failure injection, debugfs command failure injection, global pending injection state, opcode/service-action resolution, invalid-opcode checks, well-known-LUN permission checks, optional strict CDB mask validation, pending unit attention handling, stopped-device not-ready handling, fake read/write bypass, every-Nth fake timeout, and response-function selection.

Completion dispatch has three exits. Normal and fake-read/write paths reach `fini`, where delay flags select an immediate response, a long SSU/synchronize-cache style delay, or the configured global jiffy/nanosecond delay. Invalid command or service-action cases jump to `check_cond` and schedule a CHECK CONDITION response without a response function. Missing device/LUN cases jump to `err_out` and schedule a `DID_NO_CONNECT` host result with no `devip`.

The polling path is separate from `queuecommand` but depends on state set by `schedule_resp()`. `sdebug_blk_mq_poll()` iterates active tags; `sdebug_blk_mq_poll_iter()` filters by hardware queue and in-flight state, checks `sd_dp->defer_t == SDEB_DEFER_POLL` under the per-command lock, compares `cmpl_ts` with boot time, updates statistics, and calls `scsi_done()`.

The reserved-command abort path is also separate from normal command dispatch. The reserved command's private data identifies the original unique tag. `scsi_debug_abort_cmd()` looks up that command with `scsi_host_find_tag()`, obtains its private deferred-command state, calls `scsi_debug_stop_cmnd()` while holding the command lock, and returns `DID_OK` or `DID_ERROR` on the internal command before `scsi_debug_process_reserved_command()` completes it.

Probe configures host-wide behavior before registration. It allocates a host from `sdebug_driver_template`, applies queue limits and mq/poll settings, stores the host in `sdebug_host_info`, derives target and LUN limits, sets DIF/DIX protection and guard mode, refreshes cached verbose/injection booleans, enables statistics if every-Nth injection needs counters, calls `scsi_add_host()`, then scans on success.

## State And Data

- `struct sdebug_dev_info` state used here includes `stopped`, `create_ts`, `uas_bm`, `inject_err_list`, `zstate`, and host linkage through `sdbg_host->dev_info_list`.
- Global queue and timing state includes `sdebug_max_queue`, `SDEBUG_CANQUEUE`, `submit_queues`, `poll_queues`, `sdebug_jdelay`, `sdebug_ndelay`, `sdebug_every_nth`, `sdeb_tur_ms_to_ready`, `sdebug_fake_rw`, `sdebug_strict`, `sdebug_statistics`, `sdebug_verbose`, `sdebug_opts`, and `sdeb_inject_pending`.
- Command-private state is `union sdebug_priv`: ordinary commands use `struct sdebug_scsi_cmd` with a lock and `struct sdebug_defer`; reserved commands use `struct sdebug_internal_cmd`.
- Opcode dispatch depends on `opcode_ind_arr[opcode]`, `opcode_info_arr`, possible attached opcode arrays, opcode flags such as `F_INV_OP`, `F_M_ACCESS`, `F_SKIP_UA`, `F_RL_WLUN_OK`, `F_FAKE_RW`, `F_DELAY_OVERR`, `F_LONG_DELAY`, `F_SYNC_DELAY`, `F_SA_LOW`, and `F_SA_HIGH`, plus device-selection masks from `sdebug_get_devsel()`.
- Error injection state is per-device and RCU-walked via `devip->inject_err_list`. `cnt` semantics are visible but subtle: zero disables, nonzero enables, and negative counts are incremented toward zero after use.
- Host lifecycle state is held in `struct sdebug_host_info`, especially `shost` and `dev_info_list`.

## Dependencies

This chunk depends heavily on earlier definitions in the same file: `struct sdebug_dev_info`, `struct opcode_info_t`, opcode tables, opcode-to-index mapping, flag definitions, `make_ua()`, `mk_sense_*()` helpers, `find_build_dev_info()`, `sdebug_get_devsel()`, `schedule_resp()`, deferred completion helpers, debugfs error-injection setup, reset/abort handlers, target/device lifecycle hooks, and module parameter globals.

It also depends on kernel SCSI and block-mq APIs: `scsi_change_queue_depth()`, `scsi_block_requests()`, `scsi_unblock_requests()`, `scsi_done()`, `scsi_add_host()`, `scsi_scan_host()`, `scsi_remove_host()`, `scsi_host_put()`, `scsi_host_alloc()`, `scsi_host_set_prot()`, `scsi_host_set_guard()`, `scsi_host_find_tag()`, `blk_mq_map_queues()`, `blk_mq_tagset_busy_iter()`, `blk_mq_unique_tag*()`, request polling flags, host protection constants, RCU list traversal, atomics, spinlocks, mutexes, hrtimers, workqueues, and kernel time helpers.

## Risks And Edge Cases

- `scsi_debug_abort_cmd()` computes `to_be_aborted_sdsc = scsi_cmd_priv(to_be_aborted_scmd)` before checking whether `to_be_aborted_scmd` is NULL. If `scsi_host_find_tag()` can return NULL, this ordering is a visible null-dereference risk in this chunk.
- `sdebug_timeout_cmd()`, `sdebug_fail_queue_cmd()`, and `sdebug_fail_cmd()` walk `inject_err_list` under `rcu_read_lock()` but update `err->cnt` after finding a match. The surrounding code may rely on debugfs/list-lock discipline from earlier chunks, but this chunk alone shows unsynchronized count mutation in command context.
- `sdebug_fail_cmd()` copies `*err` into `*info` after dropping the RCU read lock and after dereferencing `err` again for count updates, sense fields, and result fields. If the lifetime is not otherwise protected by the injection subsystem, this is a possible use-after-free pattern.
- `sdebug_map_queues()` mutates global `submit_queues` and `poll_queues` indirectly through probe-time trimming. Multiple hosts are intended to receive the same answer, but probe mutates module-global queue parameters, so later hosts see the trimmed values.
- `sdebug_blk_mq_poll_iter()` calls `scsi_done()` on polled commands but does not visibly clear `sd_dp->defer_t`; correctness depends on SCSI/block-mq in-flight state and command reuse initialization outside the polling loop.
- `resp_not_ready()` uses boot-time deltas and converts remaining time to milliseconds for TUR sense information. Boundary behavior near timer expiry is handled by clearing `stopped`, but non-TUR commands during the becoming-ready window still receive CHECK CONDITION without remaining-time information.
- The `sdebug_fake_rw` path jumps to completion before selecting `pfp`; if `errsts` is zero this intentionally completes eligible fake read/write commands without invoking their response functions, bypassing media/data/protection side effects.
- Strict CDB validation only checks bytes `1..min(len_mask[0], 15)`, so variable-length CDB bytes beyond byte 15 are intentionally outside the generic mask validation.
- `sdebug_driver_remove()` frees `zstate` and `sdebug_dev_info` entries after `scsi_remove_host()`, relying on SCSI teardown and `sdev_destroy` having already handled debugfs and error-injection state.

## Unresolved Cross-Chunk References

- `schedule_resp()` and deferred completion setup define exactly how `pfp`, `delta_jiff`, `ndelay`, polled requests, abort injection, and immediate completion interact; this chunk calls it but does not contain its full implementation.
- Opcode table construction and `opcode_ind_arr` consistency are assumed by `scsi_debug_queuecommand()`. Invalid table mappings could make `oip = &opcode_info_arr[sdeb_i]` unsafe, but the mapping logic is outside this range.
- `make_ua()` and unit-attention bit semantics determine which commands are blocked before response handling; this chunk only shows the dispatch gate.
- `find_build_dev_info()` owns allocation, initialization, list insertion, and initial `stopped` state for `devip`; this chunk consumes that state and frees it at host removal.
- Error-injection debugfs write paths determine how `inject_err_list` entries are allocated, counted, locked, and removed. This chunk only shows command-side consumption.
- `scsi_debug_stop_cmnd()` decides whether a deferred command can be cancelled; this chunk only shows the reserved-command wrapper around it.
- Probe-time globals such as `have_dif_prot`, `sdebug_dif`, `sdebug_dix`, `sdebug_guard`, `submit_queues`, and `poll_queues` are validated and exposed elsewhere through module parameters and driver attributes.
