# Research: sources/bpf-next/drivers/scsi/scsi_debug.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/scsi/scsi_debug.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/scsi/scsi_debug.c/chunk-41a30882e6d1-00001-of-00002_research.md` |
| 2 | 262144-282096 | `Docs/researches/chunks/sources/bpf-next/drivers/scsi/scsi_debug.c/chunk-41a30882e6d1-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-41a30882e6d1-00001-of-00002`

## `sources/bpf-next/drivers/scsi/scsi_debug.c`

This chunk implements most of the Linux `scsi_debug` pseudo SCSI low-level driver: an in-kernel simulated SCSI adapter/device used to exercise SCSI mid-layer, block, error-handling, provisioning, DIF/DIX, tape, and zoned block behavior without real hardware. The file registers a pseudo bus/driver, module parameters, sysfs/debugfs/proc interfaces, emulated SCSI command dispatch metadata, backing RAM stores, and many command response handlers.

Important symbols and structures include `sdebug_dev_info`, `sdebug_host_info`, `sdeb_store_info`, `sdeb_zone_state`, `sdebug_defer`, `sdebug_scsi_cmd`, and `opcode_info_t`. `sdebug_dev_info` is the per-LUN state container: target/LUN identity, unit-attention bitmap, stopped state, ZBC zone state, tape state, debugfs error injection list, and host backpointer. `sdeb_store_info` owns simulated media buffers: `storep`, optional DIF tuples, provisioning bitmap, and rwlocks. `opcode_ind_arr` and `opcode_info_arr` form the central CDB decode/validation table, mapping opcodes/service actions to response functions and device-type masks.

Configuration is almost entirely module/sysfs driven. Defaults cover host/target/LUN counts, queue depth, CDB length, device size, logical block size, logical block provisioning, DIF/DIX, fake read/write mode, delays, tape defaults, ZBC defaults, atomic write limits, statistics, UUID behavior, and error injection. `module_param_named()` exposes many startup parameters, while `DRIVER_ATTR_*` attributes under the pseudo driver add runtime-changing behavior such as `delay`, `ndelay`, `opts`, `fake_rw`, `num_tgts`, `max_luns`, `virtual_gb`, `add_host`, `cdb_len`, `random`, and stats.

The visible command implementation is broad. It handles INQUIRY and many VPD pages, REPORT LUNS, REQUEST SENSE, MODE SENSE/SELECT, LOG SENSE, READ CAPACITY 10/16, READ/WRITE variants, WRITE SAME, WRITE SCATTERED, COMPARE AND WRITE, UNMAP, GET LBA STATUS, GET STREAM STATUS, SYNCHRONIZE CACHE, PRE-FETCH, VERIFY, tape commands such as READ/WRITE(6), LOCATE, SPACE, REWIND, FORMAT MEDIUM, ERASE, and ZBC commands such as REPORT/OPEN/CLOSE/FINISH/RESET WRITE POINTER zone. Sense construction helpers centralize fixed/descriptor sense and invalid-field reporting.

Dependencies are Linux kernel SCSI/block internals: `scsi_cmnd`, `scsi_device`, `Scsi_Host`, `scsi_done`, `blk_mq` tags, scatterlist copy helpers, hrtimers/workqueues, xarray, debugfs, proc/seq_file, UUIDs, T10 PI/DIF helpers, and unaligned endian accessors. It also depends on local SCSI driver headers `sd.h` and `scsi_logging.h`.

Integration role: this driver plugs into the SCSI mid-layer as a pseudo adapter and uses `device_initcall(scsi_debug_init)` plus `module_exit(scsi_debug_exit)`. It creates pseudo hosts/devices, exposes `/proc/scsi/scsi_debug`, debugfs entries per target/device, sysfs driver attributes, and a backing xarray of RAM stores. Command completion can be immediate, delayed by hrtimer, delayed by workqueue, or polled. Error handling paths implement abort, LUN reset, target reset, bus reset, and host reset simulation, including debugfs-controlled failure injection.

Notable risks and sharp edges:
- Many global mutable settings affect all hosts/devices, so runtime sysfs changes can have wide impact.
- Some paths intentionally use `BUG_ON()` for internal invariant violations, especially fake-RW/store misuse and UNMAP payload assumptions.
- The code has multiple concurrency layers: host list mutex, per-store rwlocks, RCU error-injection lists, hrtimer/workqueue completion state, blk-mq busy iteration, and optional `no_rwlock` bypass.
- Tape and ZBC emulation maintain complex state machines; boundary, EOD/EOP/filemark, zone-capacity, gap-zone, and open-zone accounting errors would be high-impact.
- `resp_comp_write()` appears suspicious in this chunk: `comp_write_worker()` returns `false` on successful comparison in the first `memcmp()` path because `memcmp()` returns `0`, so its boolean handling deserves careful study before relying on it.
- The chunk ends truncated at `device_unregiste`, so host removal cleanup cannot be fully assessed here.

Study notes: start by understanding `opcode_info_arr` because it defines what commands are legal and which handler receives them. Then follow one command path through `schedule_resp()` into a `resp_*()` handler and back to `scsi_done()`. For storage semantics, distinguish data locks from metadata locks: data protects media bytes, metadata protects provisioning/DIF/ZBC state. For ABI-facing behavior, module parameters, driver attributes, proc output, debugfs `error`, VPD pages, sense codes, and CDB validation masks are the main externally observable surfaces.

### Chunk 2: `chunk-41a30882e6d1-00002-of-00002`

## `sources/bpf-next/drivers/scsi/scsi_debug.c`

**Purpose:**  
This chunk implements late-stage SCSI debug driver behavior: queue depth changes, fake timeouts, not-ready responses, blk-mq queue mapping and polling, error injection handling, reserved abort commands, the main `queuecommand` dispatch path, command-private initialization, and driver probe/remove registration for the pseudo SCSI host.

**Important symbols/configuration:**

- `sdebug_change_qdepth()` clamps requested queue depth to `[1, SDEBUG_CANQUEUE]`, blocks all queues while changing depth, and optionally logs with `SDEBUG_OPT_Q_NOISE`.
- `fake_timeout()` and `sdebug_timeout_cmd()` simulate command timeouts via global options or per-device injected errors.
- `resp_not_ready()` emits `NOT_READY` sense data for stopped devices, including TEST UNIT READY progress timing via `scsi_set_sense_information()`.
- `sdebug_map_queues()` configures blk-mq queue maps for default and poll hardware contexts using `submit_queues` and `poll_queues`.
- `sdebug_blk_mq_poll()` scans busy tags and completes poll-deferred commands whose completion timestamp has expired.
- `sdebug_fail_queue_cmd()` and `sdebug_fail_cmd()` implement injected queue failures and SCSI command failures from `devip->inject_err_list`.
- `scsi_debug_queuecommand()` is the central command dispatch path: validates LUN/opcode/service action, handles unit attentions, stopped-device state, fake RW, timeout/failure injection, and schedules responses through `schedule_resp()`.
- `sdebug_driver_template` wires this implementation into the SCSI mid-layer via callbacks including `.queuecommand`, `.mq_poll`, reset handlers, queue depth changes, target lifecycle, and reserved command handling.
- `sdebug_driver_probe()` allocates and configures a `Scsi_Host`, sets queue topology, protection/DIF/DIX flags, scan behavior, and adds the host.
- `pseudo_lld_bus` registers the pseudo bus probe/remove hooks and driver attributes.

**Dependencies and integration role:**  
The code is tightly integrated with the Linux SCSI mid-layer and block multiqueue infrastructure. It uses `struct scsi_cmnd`, `struct Scsi_Host`, `scsi_done()`, `scsi_add_host()`, `scsi_scan_host()`, blk-mq tag iteration, queue maps, SCSI sense helpers, protection flags, and host template callbacks. It also depends on driver-local structures such as `sdebug_dev_info`, `sdebug_scsi_cmd`, `sdebug_defer`, `sdebug_err_inject`, opcode metadata tables, and global module parameters/options defined elsewhere in the same driver.

**Risks and edge cases:**

- `scsi_debug_abort_cmd()` derives `to_be_aborted_sdsc` from `to_be_aborted_scmd` before checking whether `to_be_aborted_scmd` is `NULL`; in this visible chunk that is a potential null dereference ordering bug.
- Error injection list traversal uses RCU, but fields like `err->cnt` are modified after lookup; correctness depends on lifetime and mutation rules not visible in this chunk.
- `sdebug_map_queues()` uses `BUG_ON()` if the default hardware context has zero queues, making invalid queue configuration fatal.
- `poll_queues` and `submit_queues` are global tunables adjusted during probe; multiple hosts may share mutated values.
- Fake timeout paths return `0` without completing the command, intentionally relying on timeout behavior. That is correct for simulation but easy to misread as a lost completion bug.
- `resp_not_ready()` performs time arithmetic in nanoseconds and converts to milliseconds for sense information; boundary behavior depends on `sdeb_tur_ms_to_ready`.

**Study notes:**

- Read `scsi_debug_queuecommand()` as the main control-flow map for this driver: injection, opcode lookup, strict CDB validation, UA handling, stopped media behavior, fake RW, timeout simulation, then deferred completion.
- The driver models asynchronous completion through `schedule_resp()` and command-private `sdebug_defer` state initialized in `sdebug_init_cmd_priv()`.
- Poll mode is implemented by iterating the host tag set and completing only commands marked `SDEB_DEFER_POLL` whose `cmpl_ts` has passed.
- Probe-time queue setup determines how the simulated host appears to blk-mq, especially with `submit_queues`, `poll_queues`, `host_tagset`, and `nr_maps`.
- The host template is the ABI-facing integration surface for the SCSI core; changes there alter how the mid-layer calls into this pseudo driver.
