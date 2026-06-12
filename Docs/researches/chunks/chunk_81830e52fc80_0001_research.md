# Chunk Research: chunk_81830e52fc80_0001

Source path: `sources/linux/drivers/scsi/scsi_debug.c`
Line range: 1-8969

## Scope Summary

This chunk contains almost the full `scsi_debug` pseudo low-level SCSI adapter implementation up to the start of host removal. It defines module defaults, SCSI opcode metadata, command response handlers, in-memory backing-store logic, tape emulation, zoned block command emulation, DIF/DIX protection handling, debugfs/sysfs control surfaces, host/device allocation, initialization, and deferred command completion. The file continues past this chunk with queue depth, timeout/failure injection during `queuecommand`, block-mq polling, host-template callbacks, probe/remove, and pseudo bus definitions.

## APIs And Entry Points

- Module-facing configuration uses many `module_param_named()` and `MODULE_PARM_DESC()` declarations for `add_host`, `delay`, `ndelay`, `dev_size_mb`, `dif`, `dix`, `fake_rw`, logical block provisioning flags, atomic write limits, ZBC settings, queue counts, `ptype`, `max_luns`, `virtual_gb`, and similar knobs.
- Driver sysfs attributes under `/sys/bus/pseudo/drivers/scsi_debug` are built from `sdebug_drv_attrs` and have custom show/store hooks for settings that need side effects. Examples include `delay_store()`, `ndelay_store()`, `opts_store()`, `fake_rw_store()`, `num_tgts_store()`, `lun_format_store()`, `max_luns_store()`, `virtual_gb_store()`, `add_host_store()`, `statistics_store()`, `cdb_len_store()`, and `group_number_stats_store()`.
- `/proc/scsi/scsi_debug/<host_id>` information is provided by `scsi_debug_info()`, `scsi_debug_show_info()`, and `scsi_debug_write_info()`. The write path requires `CAP_SYS_ADMIN` and `CAP_SYS_RAWIO` and updates `sdebug_opts`.
- Debugfs exposes per-target `fail_reset` and per-device `error` controls. `sdebug_error_write()` parses error-injection records, `sdebug_error_show()` reports them, and `sdebug_target_reset_fail_write()` toggles target reset failure injection.
- SCSI device lifecycle hooks in this chunk include `sdebug_target_alloc()`, `sdebug_target_destroy()`, `scsi_debug_sdev_init()`, `scsi_debug_sdev_configure()`, and `scsi_debug_sdev_destroy()`.
- Error-handling callbacks implemented here include `scsi_debug_abort()`, `scsi_debug_device_reset()`, `scsi_debug_target_reset()`, `scsi_debug_bus_reset()`, and `scsi_debug_host_reset()`.
- Module lifecycle entry/exit is `device_initcall(scsi_debug_init)` and `module_exit(scsi_debug_exit)`.
- Host/store management APIs in this chunk include `sdebug_add_store()`, `sdebug_erase_store()`, `sdebug_erase_all_stores()`, `sdebug_add_host_helper()`, `sdebug_do_add_host()`, and the beginning of `sdebug_do_remove_host()`.

## Command Dispatch Metadata

- `struct opcode_info_t` describes supported commands by opcode, service action, device-type mask, flags, response callback, attached alternate forms, and CDB length/mask information.
- `opcode_ind_arr[256]` maps CDB opcode byte zero to `SDEB_I_*` indices. `opcode_info_arr[]` is the canonical table used for command validation and response selection.
- Overflow arrays describe alternate CDBs sharing one logical index: `read_iarr`, `write_iarr`, `verify_iarr`, `sa_in_16_iarr`, `vl_iarr`, `maint_in_iarr`, `write_same_iarr`, `reserve_iarr`, `release_iarr`, `sync_cache_iarr`, `pre_fetch_iarr`, `zone_out_iarr`, and `zone_in_iarr`.
- Flags such as `F_D_IN`, `F_D_OUT`, `F_SKIP_UA`, `F_SA_LOW`, `F_SA_HIGH`, `F_FAKE_RW`, `F_M_ACCESS`, `F_SSU_DELAY`, and `F_SYNC_DELAY` encode transfer direction, unit-attention behavior, service-action decoding, media access requirements, and response delay behavior.
- Many callbacks are declared before the command table and implemented in this chunk, including inquiry, mode/log sense, read/write, verify, write same, compare/write, unmap, report zones, zone management, tape commands, and supported-operation reporting. Some dispatch usage and validation likely occurs after line 8969 in the queuecommand section.

## Core State

- Global module parameters hold simulated device shape and behavior: host/target/LUN counts, queue depths, CDB length preference, delays, fake read/write mode, backing store size, sector size, virtual capacity, write protect, SCSI level, removable flag, protection settings, logical block provisioning settings, atomic write limits, ZBC model and zone settings, statistics, and fault-injection controls.
- `struct sdebug_host_info` links pseudo hosts in `sdebug_host_list`, points to `Scsi_Host`, owns a pseudo `device`, has an xarray store index (`si_idx`), and contains the per-host `dev_info_list`.
- `struct sdebug_dev_info` is the central per-LU state. It stores channel/target/lun identity, LU UUID, host pointer, unit-attention bitmap, stopped state, ZBC zone state/counters, tape state, debugfs entry, and per-device RCU error-injection list.
- `struct sdeb_store_info` is the per-store backing object in `per_store_arr`: `storep` for user data, optional `dif_storep` for protection tuples, optional `map_storep` for logical block provisioning state, and locks for data, metadata, and per-sector access.
- `sdeb_first_idx`, `sdeb_most_recent_idx`, and the `SDEB_XA_NOT_IN_USE` xarray mark track reusable stores, especially for `per_host_store` and `fake_rw` transitions.
- Counters include command/completion statistics, reset counts, aborts, DIF/DIX error counts, mq poll count, almost-task-set-full count, and per-stream/group write counters.
- `struct sdebug_defer` plus `struct sdebug_scsi_cmd` hold per-command deferred completion state: hrtimer, execute_work, completion timestamp, issuing CPU, aborted flag, and defer type.

## Control Flow

- Initialization validates module parameters, normalizes `ndelay`, DIF/DIX, LUN format, max queue settings, ZBC model, capacity, geometry, LBP settings, and initializes the per-store xarray.
- If not in `fake_rw`, `scsi_debug_init()` creates at least one store with `sdebug_add_store()`, registers the root pseudo device, pseudo bus, and driver, creates debugfs root, then adds configured hosts through `sdebug_add_host_helper()` or `sdebug_do_add_host()`.
- `sdebug_add_host_helper()` allocates an `sdebug_host_info`, selects or clears a store mark, preallocates `sdebug_dev_info` objects for `num_tgts * max_luns`, links the host into `sdebug_host_list`, registers the pseudo adapter device, and increments `sdebug_num_hosts`.
- Device configuration finds or creates a matching `sdebug_dev_info`, initializes tape storage if `ptype` is tape, assigns `sdev->hostdata`, configures CDB length preferences, optional `allow_restart`, and creates per-device debugfs injection file.
- SCSI command response functions parse CDB fields, validate ranges and feature bits, perform backing-store or metadata operations, populate sense on errors, and copy data via scatter-gather helpers. The actual `queuecommand` path that selects these response functions is outside this chunk.
- `schedule_resp()` receives a selected response callback and result, invokes the callback, applies injected transport errors, and either completes immediately with `scsi_done()`, arms an hrtimer, schedules work, or sets a polled completion timestamp.
- Abort/reset paths use internal reserved commands and tag-set iteration to stop deferred timers/work, mark aborted commands, set unit attentions, reset tape state, and optionally fail via debugfs-injected controls.
- Exit removes all hosts, unregisters driver/bus/root device, erases all stores, destroys the xarray, and removes debugfs root.

## SCSI Response Behavior

- Sense helpers include `mk_sense_invalid_fld()`, `mk_sense_buffer()`, `mk_sense_info_tape()`, and `mk_sense_invalid_opcode()`. They populate fixed or descriptor sense based on `sdebug_dsense`, with tape-specific information fields in fixed format.
- `resp_inquiry()` builds standard inquiry and many VPD pages: supported VPD pages, serial, device identification, software interface, management network addresses, extended inquiry, mode page policy, SCSI ports, ATA information, block limits, block characteristics, logical block provisioning, ZBC characteristics, and block limits extension.
- `resp_report_luns()` emits normal LUNs and optionally the REPORT LUNS well-known LUN, respects `no_lun_0`, supports flat LUN address format, and clears LUNS_CHANGED UAs for the target.
- `resp_requests()` returns request sense data reflecting stopped/not-ready state, information-exceptions test state, or no-sense empty data.
- Mode sense/select covers disk, tape, SAS, control, caching, informational exceptions, grouping, compression, and tape partition mode pages. `resp_mode_select()` mutates global mode pages, write protect, descriptor sense, tape density/block size, pending tape partitioning, and sets MODE_CHANGED UA.
- `resp_log_sense()` supports temperature and informational exception log pages and selected subpages.
- Capacity, target port groups, supported operation codes, supported task-management functions, read block limits, get LBA status, get stream status, sync cache, and prefetch each synthesize standard-shaped responses from current module/device state.

## Backing Store, Protection, And Provisioning

- `lba2fake_store()` maps an LBA to `storep`, wrapping modulo `sdebug_store_sectors`; this lets virtual capacity exceed the allocated store.
- Data transfer helpers copy to/from scatterlists: `fill_from_dev_buffer()`, `p_fill_from_dev_buffer()`, `fetch_to_dev_buffer()`, `do_device_access()`, and `do_dout_fetch()`.
- Data locking is layered. `macc_data_lck` models atomic versus non-atomic write exclusion, `macc_sector_lck` guards per-sector reads/writes, `macc_meta_lck` guards metadata such as ZBC and LBP, and `sdeb_fake_rw_lck` backs fake_rw metadata lock paths. `sdebug_no_rwlock` makes these lock wrappers sparse annotations only.
- Read/write handlers parse READ/WRITE 6/10/12/16/32 and XDWRITEREAD forms, enforce device access constraints, inject short transfers, medium errors, recovered/DIF/DIX errors, update write group stats, map LBP regions on write, and advance ZBC write pointers.
- DIF/DIX support uses `dif_storep`, `dif_compute_csum()`, `dif_verify()`, `dif_copy_prot()`, `prot_verify_read()`, and `prot_verify_write()`. It checks guard/ref tags according to T10 PI type, DIX protection flags, and CDB protect bits, and maintains `dix_reads`, `dix_writes`, and `dif_errors`.
- Logical block provisioning uses `map_storep`, `lba_to_map_index()`, `map_index_to_lba()`, `map_state()`, `map_region()`, `unmap_region()`, `resp_unmap()`, and `resp_get_lba_status()`. Unmapped data is zeroed or filled with `0xff` depending on `lbprz`, and DIF tuples are reset to `0xff`.
- Compare/write and verify reuse `comp_write_worker()`, which compares wrapped store ranges and optionally writes the second half of the parameter data on match.
- Atomic write support is gated by `scsi_debug_atomic_write()` and `sdebug_atomic_wr`. `resp_atomic_write()` validates LBA alignment, length granularity, boundary count, and max length, then writes via `do_device_access(..., atomic=true)`.

## Tape Emulation

- Tape state uses fixed-size `struct tape_block` entries with top-bit flags for filemark and EOD plus lower bits for data size. Only a 4-byte data preview is stored per logical tape block.
- Tape mode pages and commands support block limits, locate, write filemarks, space, read position, rewind, format medium, erase, read, and write.
- `partition_tape()` configures up to two partitions within `TAPE_UNITS`; `process_medium_part_m_pg()` stages partition changes from mode select; `resp_format_medium()` applies pending or default partitioning.
- `resp_read_tape()` handles fixed and variable reads, SILI/ILI behavior, filemarks, EOD, EOP/EOM, residuals, and location advancement. `resp_write_tape()` writes block markers and 4 bytes of data, creates trailing EOD, emits early warning near end of partition, and handles overflow.
- Reset paths call `scsi_tape_reset_clear()` to restore tape block size, density, partition, compression flag, locations, and pending partition state without necessarily repartitioning media.

## ZBC/Zoned Emulation

- ZBC state is per `sdebug_dev_info`, with `zstate` descriptors for conventional, sequential write required/preferred, and gap zones. Zone condition, start, size, write pointer, and non-sequential-resource flag are tracked.
- `sdebug_device_create_zones()` computes zone size/capacity, conventional/sequential/gap zone counts, open-zone limits, allocates zone states, and initializes write pointers and conditions.
- `zbc_zone()` maps an LBA to a zone, including gap-zone adjustment when zone capacity is smaller than zone size.
- Access validation in `check_zbc_access_params()` enforces read crossing rules, write gap rejection, conventional/sequential zone boundary rules, full-zone rejection, sequential write pointer alignment, and implicit open rules with max-open enforcement.
- Zone state transitions are implemented by `zbc_open_zone()`, `zbc_close_zone()`, `zbc_set_zone_full()`, `zbc_inc_wp()`, `zbc_finish_zone()`, and `zbc_rwp_zone()`, with all-zone variants for open/close/finish/reset write pointer.
- Response handlers `resp_report_zones()`, `resp_open_zone()`, `resp_close_zone()`, `resp_finish_zone()`, and `resp_rwp_zone()` lock metadata, validate start LBAs and ALL bits, emit ZBC sense codes, and update zone condition counters.

## Error Injection, Debug, And Statistics

- `struct sdebug_err_inject` supports timeout, failed queuecommand return, failed command result/sense, failed abort, and failed LUN reset by command opcode or wildcard. Add/remove/list operations are RCU-protected per device.
- Global `sdebug_opts` injects medium errors, command timeout behavior, recovered errors, transport errors, DIF/DIX errors, short transfer, host busy, command abort, unaligned write, task-set-full noise, and verbose logging.
- `sdebug_every_nth` with `sdebug_cmnd_count` selects periodic injections; `tweak_cmnd_count()` aligns the counter while blocking queues.
- Statistics visible through proc/sysfs include command count, completions, completion CPU mismatch, almost task set full, mq polls, reset/abort counts, DIX/DIF counters, busy tag ranges per submit queue, and group-number write counts.

## Dependencies

- Kernel APIs: SCSI mid-layer (`scsi_cmnd`, `scsi_device`, `Scsi_Host`, `scsi_done`, sense helpers, protection SG lists), block-mq tag iteration and unique tags, scatter-gather copy helpers, hrtimers, workqueues, xarray, debugfs, proc/seq_file, module params, pseudo bus/device registration, locks/atomics/RCU, UUID generation, random timing, and VM allocation.
- SCSI standards behavior is encoded for SPC/SBC/SSC/ZBC command responses, mode/log pages, VPD pages, unit attentions, task management, DIF/DIX/T10 PI, logical block provisioning, and ZBC sense details.
- Local headers `sd.h` and `scsi_logging.h` provide SCSI disk/support definitions and logging helpers used by this driver.

## Risks And Edge Cases

- This chunk is highly stateful and many sysfs stores mutate globals used by active command paths. Some stores block/unblock queues and check host busy state, but others directly mutate values such as `sdebug_opts`, `sdebug_dsense`, `sdebug_ptype`, `sdebug_no_rwlock`, `sdebug_random`, and `sdebug_removable`.
- `fake_rw_store()` and per-host-store reuse manipulate xarray marks and host `si_idx` values; incorrect store marking could leave hosts pointing at erased or unintended stores.
- Backing data wraps modulo `sdebug_store_sectors`, while `sdebug_capacity` may be virtual and larger; tests must account for intentional aliasing.
- Several paths rely on `BUG_ON()` for internal consistency, including provisioning payload length, DIF/DIX assumptions, and parser table correctness. Bad inputs from an unexpected caller can become kernel BUGs rather than clean SCSI sense.
- Lock elision through `sdebug_no_rwlock` deliberately disables real synchronization and can expose races in data, metadata, and provisioning maps.
- Tape emulation stores only four payload bytes per block while reporting variable/fixed lengths; it is behavioral simulation rather than full data fidelity.
- ZBC and LBP metadata share backing store assumptions; reset-write-pointer zeroes only up to current write pointer and may interact with wrapped store addressing if virtual capacity is larger than store sectors.
- `resp_log_sense()` uses `SDEBUG_MAX_INQ_ARR_SZ` in its final min calculation despite the log sense buffer being `SDEBUG_MAX_LSENSE_SZ`; it is harmless because the inquiry size is larger, but it is a confusing cross-constant dependency.
- `scsi_debug_init()` error unwinding erases only the initial store index on early failure and relies on host-add failure paths for later allocation cleanup.

## Unresolved Cross-Chunk References

- The requested range ends inside `sdebug_do_remove_host()` after `device_unregister(&sdbg_host->dev);`; cleanup of associated store marks/devices and any final host-removal details continue after line 8969.
- The actual `scsi_debug_queuecommand()` dispatcher, CDB parser validation using `opcode_info_arr`, timeout/fail command injection hooks, block-mq polling implementation, queue-depth changes, host template, driver probe/remove, and pseudo bus definition are declared or referenced in this chunk but implemented after line 8969.
- `schedule_resp()` expects a caller to choose `pfp`, `scsi_result`, and delay values; the policy for invalid opcodes, UAs, media access checks, stopped/not-ready handling, and fake_rw bypass is likely in the later queuecommand path.
- `sdebug_change_qdepth`, `fake_timeout`, `resp_not_ready`, `sdebug_map_queues`, `sdebug_timeout_cmd`, `sdebug_fail_queue_cmd`, `sdebug_fail_cmd`, `sdebug_init_cmd_priv`, `sdebug_driver_template`, `sdebug_driver_probe`, and `sdebug_driver_remove` are visible in symbol scans but outside this chunk.
- Host/device teardown interactions with `sdebug_release_adapter()` and `scsi_debug_sdev_destroy()` depend on the later removal/probe code and host template callbacks.
