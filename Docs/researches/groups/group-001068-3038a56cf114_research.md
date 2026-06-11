## `sources/bpf-next/drivers/block/rnbd/rnbd-clt-sysfs.c`
Purpose: client-side sysfs control plane for RNBD mapping/unmapping/remapping/resizing and per-device status exposure. It creates `/sys/class/rnbd-client/ctl` plus per-disk `rnbd` kobjects and `/sys/class/rnbd-client/ctl/devices/*` symlinks.

Important symbols/configuration:
- `rnbd_clt_parse_map_options()` parses `map_device` arguments: `sessname`, `path`, `device_path`, optional `dest_port`, `access_mode`, `nr_poll_queues`.
- Mandatory options are enforced via `rnbd_opt_mandatory[]`: `device_path` and `sessname`; `path` is only needed indirectly when a new session must be created.
- Per-device attributes: `state`, `nr_poll_queues`, `mapping_path`, `access_mode`, `session`, plus writable `unmap_device`, `resize`, `remap_device`.
- Top-level writable `map_device` entry maps a remote device and then wires sysfs/kobject state.

Dependencies:
- Linux kobject/sysfs/device/class APIs.
- RTRS address parsing via `rtrs_addr_to_sockaddr()`.
- Core client operations in `rnbd-clt.c`: `rnbd_clt_map_device`, `rnbd_clt_unmap_device`, `rnbd_clt_remap_device`, `rnbd_clt_resize_disk`.

Integration role:
- User entry point for lifecycle management.
- Bridges text sysfs commands into structured RNBD session/device creation and teardown.
- Handles symlink naming by normalizing `pathname` into `pathname@sessname`.

Risks:
- Fixed `paths[6]` limit in `map_device_store()` caps multipath fanout.
- Mandatory-mask logic only requires `device_path` and `sessname`; missing `path` is allowed and later handled by session lookup/creation logic.
- `unmap_device_store()` explicitly warns that device may vanish after unmap; callers must not touch `dev` afterward.
- Sysfs removal races are handled defensively with module refs and `sysfs_remove_file_self`, but this area is concurrency-sensitive.

Study notes:
- `state_show()` intentionally emits legacy strings `"open"`/`"closed"` for mapped/disconnected states due to CLI compatibility.
- `rnbd_clt_add_dev_kobj()` nests the `rnbd` kobject under the block disk device, not under the class control node.
- `destroy_sysfs_files()` explicitly removes the default group before destroying the class device.

## `sources/bpf-next/drivers/block/rnbd/rnbd-clt.c`
Purpose: RNBD client block driver proper. It manages RTRS sessions, maps remote block devices into local `gendisk`s, translates block requests into RNBD protocol messages, and handles reconnect/remap/unmap flows.

Important symbols/configuration:
- Global state: `rnbd_client_major`, `index_ida`, `sess_list`, `sess_lock`, `rnbd_clt_wq`.
- Refcount helpers: `rnbd_clt_get/put_sess`, `rnbd_clt_get/put_dev`.
- Session queue-throttling/restart logic: `rnbd_get_permit`, `rnbd_put_permit`, `rnbd_clt_dev_add_to_requeue`, `rnbd_rerun_if_needed`, `rnbd_rerun_all_if_idle`.
- Message paths: `send_msg_open`, `send_msg_close`, `send_msg_sess_info`, `send_usr_msg`, and completions `msg_*_conf`.
- Session lifecycle: `find_and_get_or_create_sess()`, `rtrs_clt_open/query`, reconnect callback `rnbd_clt_link_ev()`.
- Block layer hooks: `rnbd_queue_rq`, `rnbd_softirq_done_fn`, `rnbd_rdma_poll`, `rnbd_rdma_map_queues`, `rnbd_client_ops`.

Dependencies:
- Block multiqueue (`blk-mq`), `gendisk`, queue limits, tag sets.
- RTRS client APIs for transport, permits, requests, reconnect events, and polling.
- Protocol structs/flags from `rnbd-proto.h`.
- Sysfs layer from `rnbd-clt-sysfs.c`.

Integration role:
- Central glue between sysfs-triggered map/unmap control and fast-path block I/O.
- Owns session sharing rules: devices can share a session unless polling mode (`nr_poll_queues`) requires isolation.
- Populates local disk properties from server `OPEN_RSP` limits/capabilities.

Risks:
- Concurrency is complex: session death, reconnect, async admin messages, sysfs unmap, and block I/O all interact through refcounts, list locks, and state transitions.
- Polling-mode compatibility is enforced only at session creation/reuse time; mismatched polling configuration returns `-EINVAL`.
- `exists_devpath()` deduplicates by pathname within a session namespace, which is simple but may surprise if remote naming aliases exist.
- Failure paths are subtle: several operations deliberately drop/retain extra refs because admin message completion and request submission complete independently.
- Queue rerun fairness logic relies on memory barriers around `busy` and queue-bit updates.

Study notes:
- `RNBD_PART_BITS` reserves 64 minors per device, giving 63 partitions plus whole-disk node.
- `rnbd_client_setup_device()` sets queue discard/write-zeroes/cache/FUA features directly from server response; this is where server ABI materially shapes local block behavior.
- `process_msg_open_rsp()` is also used on reconnect; `DEV_STATE_MAPPED_DISCONNECTED` transitions back to `MAPPED` and emits `KOBJ_ONLINE`.
- Module exit first destroys sysfs control files, then closes RTRS, then unmaps devices in parallel workqueue jobs to avoid very slow serial `del_gendisk()` teardown.

## `sources/bpf-next/drivers/block/rnbd/rnbd-clt.h`
Purpose: shared client declarations for RNBD client implementation and sysfs layer.

Important symbols/configuration:
- Reconnect policy constants: `RECONNECT_DELAY 30`, `MAX_RECONNECTS -1`.
- Device states: `DEV_STATE_INIT`, `MAPPED`, `MAPPED_DISCONNECTED`, `UNMAPPED`.
- `RNBD_INLINE_SG_CNT` and `RNBD_RDMA_SGL_SIZE` tune inline SG storage based on `CONFIG_ARCH_NO_SG_CHAIN`.
- Core structs: `rnbd_iu`, `rnbd_cpu_qlist`, `rnbd_clt_session`, `rnbd_queue`, `rnbd_clt_dev`.

Dependencies:
- Includes RTRS API, protocol header, and logging macros.
- Exposes entry points implemented in `rnbd-clt.c` and `rnbd-clt-sysfs.c`.

Integration role:
- Defines the client object model shared across transport, block, and sysfs code.
- `rnbd_iu` packs either block-request or admin-message context into a single transport unit abstraction.

Risks:
- Header-level struct layout is tightly coupled to lifetime/refcount rules in `rnbd-clt.c`; misuse of unions or ref ownership would be easy in future edits.
- `sessname[NAME_MAX]` and `pathname` sizing assumptions are pervasive.

Study notes:
- `rnbd_clt_session` contains both transport/session metadata and shared blk-mq tag set.
- `rnbd_clt_dev` owns per-disk sysfs kobject and `gendisk`, but the session owns the shared tag set.

## `sources/bpf-next/drivers/block/rnbd/rnbd-log.h`
Purpose: logging macros for RNBD client and server objects with standardized `<pathname@sessname>` prefixes.

Important symbols/configuration:
- `rnbd_clt_log` / `rnbd_srv_log` helper macros.
- Severity wrappers: `rnbd_*_err`, `_err_rl`, `_info`, `_info_rl`.

Dependencies:
- Includes both client and server headers, so it depends on both object models being visible.

Integration role:
- Uniform diagnostic formatting across control path and data path.
- Rate-limited forms are used in hot/error-prone I/O paths.

Risks:
- Header mutual inclusion is delicate: this file includes `rnbd-clt.h` and `rnbd-srv.h`, while those include `rnbd-log.h` transitively through other paths; build currently relies on include guards/order.
- Macros assume `dev->pathname` and `dev->sess->sessname` exist for both client and server session-device types.

Study notes:
- Server log format includes a colon after the prefix; client format does not.

## `sources/bpf-next/drivers/block/rnbd/rnbd-proto.h`
Purpose: on-wire RNBD protocol and block-op translation helpers shared by client and server.

Important symbols/configuration:
- Protocol version constants: `RNBD_PROTO_VER_MAJOR 2`, `MINOR 2`.
- Default transport port: `RTRS_PORT 1234`.
- Message ABI structs: `rnbd_msg_hdr`, `rnbd_msg_sess_info(_rsp)`, `rnbd_msg_open`, `rnbd_msg_close`, `rnbd_msg_open_rsp`, `rnbd_msg_io`.
- Access control enum: `RNBD_ACCESS_RO/RW/MIGRATION` plus `rnbd_access_modes[]`.
- I/O flag encoding: op in low 8 bits, modifiers above via `RNBD_F_*`.
- Translators: `rnbd_to_bio_flags()` and `rq_to_rnbd_flags()`.

Dependencies:
- Kernel block request flag definitions and endian types.
- Used by both client/server runtime and server tracepoints.

Integration role:
- Defines the stable ABI validated by `BUILD_BUG_ON()` in client/server init.
- Encodes how Linux block operations are projected onto RNBD transport messages.

Risks:
- `rq_to_rnbd_flags()` sets `RNBD_F_FUA` when `op_is_flush(rq->cmd_flags)` is true; the naming suggests FUA, but the condition is based on flush semantics, so this is worth checking carefully during protocol review.
- `rnbd_access_modes[]` is `static const` in a header, so each translation unit gets its own copy.
- ABI sizes are fixed and padding/reserved fields are explicitly part of compatibility.

Study notes:
- `rnbd_msg_open_rsp` carries device geometry and capability limits used to configure the local queue.
- `max_hw_sectors` and `max_segments` exist in the response, but client code uses session-level queried limits for some queue settings rather than all response fields.

## `sources/bpf-next/drivers/block/rnbd/rnbd-srv-sysfs.c`
Purpose: server-side sysfs exposure for exported backing devices and per-session mappings.

Important symbols/configuration:
- Creates `/sys/class/rnbd-server/ctl/devices`.
- Per exported backing device kobject under `devices/<bdev>`, with nested `sessions/<sessname>`.
- Per-session attributes: `read_only`, `access_mode`, `mapping_path`, writable `force_close`.

Dependencies:
- Linux kobject/sysfs/class/device APIs.
- Server runtime types from `rnbd-srv.h`.
- `rnbd_srv_sess_dev_force_close()` and `rnbd_destroy_sess_dev()` from server core.

Integration role:
- Observability and administrative force-close surface for active exports.
- `force_close` removes the session-device sysfs object, which triggers release-driven cleanup.

Risks:
- Sysfs object destruction is tied to kobject release callbacks; force-close uses `sysfs_remove_file_self()` to avoid self-deadlock, so lifecycle reasoning matters.
- `rnbd_srv_dev_release()` and `rnbd_srv_sess_dev_release()` free objects on final kobject put, not immediately at control action time.

Study notes:
- Device sysfs is created lazily only after a backing block device has been successfully opened.
- Device session directories are named by RTRS session name, not by RNBD `device_id`.

## `sources/bpf-next/drivers/block/rnbd/rnbd-srv-trace.c`
Purpose: tracepoint instantiation unit for RNBD server trace events.

Important symbols/configuration:
- Includes helper headers, defines `CREATE_TRACE_POINTS`, then includes `rnbd-srv-trace.h`.

Dependencies:
- Must be compiled exactly once to emit tracepoint definitions.
- Depends on server and protocol type visibility before trace header inclusion.

Integration role:
- Build-time anchor for ftrace/tracepoint support.

Risks:
- Minimal logic here; correctness is mostly in include order and single-definition discipline.

Study notes:
- Comment explicitly notes helper inclusion order is required for trace event implementations.

## `sources/bpf-next/drivers/block/rnbd/rnbd-srv-trace.h`
Purpose: tracepoint schema for RNBD server session lifecycle and protocol message processing.

Important symbols/configuration:
- Event class `rnbd_srv_link_class` with concrete `create_sess` and `destroy_sess`.
- Detailed events: `process_rdma`, `process_msg_sess_info`, `process_msg_open`, `process_msg_close`.
- `TRACE_DEFINE_ENUM` and `show_rnbd_access_mode()` for readable access-mode output.

Dependencies:
- Linux tracepoint infrastructure.
- Struct visibility for `rnbd_srv_session`, `rtrs_srv_op`, and protocol message structs.

Integration role:
- Structured observability for session creation/destruction and incoming RNBD requests.

Risks:
- Trace fields depend on message layout and endianness conversions matching protocol ABI.
- `process_rdma` logs raw `flags` from `msg->rw`; interpretation still requires protocol knowledge.

Study notes:
- `process_rdma` captures both transfer payload length (`datalen`) and message body length (`usrlen`), useful for diagnosing zero-data ops like discard/write-zeroes.
- `TRACE_INCLUDE_PATH .` means the header expects local build inclusion layout.

## `sources/bpf-next/drivers/block/rnbd/rnbd-srv.c`
Purpose: RNBD server runtime. It exposes local block devices to RNBD clients over RTRS, enforces access-mode rules, maps RNBD messages to bios, and manages server sessions/device objects.

Important symbols/configuration:
- Module parameters: `port_nr` and `dev_search_path`.
- Global lists/locks: `sess_list`, `dev_list`, `sess_lock`, `dev_lock`.
- Session object model: `rnbd_srv_session`, backing-device object `rnbd_srv_dev`, session-device binding `rnbd_srv_sess_dev`.
- Request handlers: `process_rdma`, `process_msg_open`, `process_msg_close`, `process_msg_sess_info`, dispatch via `rnbd_srv_rdma_ev`.
- Access-mode enforcement: `rnbd_srv_check_update_open_perm()` limits RO/RW/MIGRATION sharing.
- Path resolution: `rnbd_srv_get_full_path()` prepends `dev_search_path` and optionally expands `%SESSNAME%`.
- RTRS integration: `rtrs_srv_open`, `rnbd_srv_link_ev`, `rtrs_srv_resp_rdma`.

Dependencies:
- RTRS server APIs.
- Block layer bio submission and block-device open helpers.
- Protocol/trace/sysfs modules.

Integration role:
- Server-side counterpart to client open/close/io/session-info messages.
- Owns export namespace and authorization semantics.
- Publishes capacity/queue/cache capabilities back in `rnbd_msg_open_rsp`.

Risks:
- Path sanitization only rejects `..`; it does not normalize arbitrary absolute/relative oddities beyond duplicate-slash cleanup in the combined path.
- `keep_id` force-close mode deliberately preserves device ID non-reuse after server-side close because the client may still reference the old ID.
- Session lock and device lock interactions are subtle during open/create sysfs/destroy flows.
- Bio creation uses `bio_alloc(file_bdev(...), !!datalen, ...)`; special zero-data operations then patch `bi_size` manually.

Study notes:
- Existing per-session reopen is idempotent by pathname: `find_srv_sess_dev()` returns the existing binding and the handler only fills a fresh response.
- `dev_search_path` supports multi-tenant export namespaces by substituting `%SESSNAME%`.
- `process_msg_sess_info()` negotiates major protocol version by `min(client, server)`.
- Server replies are sent synchronously through RTRS callback return value handling; non-I/O message handlers return errors via `rtrs_srv_resp_rdma(id, ret)`.

## `sources/bpf-next/drivers/block/rnbd/rnbd-srv.h`
Purpose: shared server declarations for runtime and sysfs code.

Important symbols/configuration:
- Structs: `rnbd_srv_session`, `rnbd_srv_dev`, `rnbd_srv_sess_dev`.
- Prototypes for sysfs creation/destruction and `rnbd_destroy_sess_dev()`.

Dependencies:
- RTRS, xarray/idr-like storage, kref, protocol definitions, logging macros.

Integration role:
- Defines the server ownership graph:
  - session owns `index_idr` mapping RNBD device IDs to `rnbd_srv_sess_dev`;
  - `rnbd_srv_dev` tracks shared backing-device state across sessions;
  - `rnbd_srv_sess_dev` binds one session to one backing device/open instance.

Risks:
- `keep_id` and `destroy_comp` make teardown semantics nontrivial.
- `pathname[NAME_MAX]` stores the client-supplied export path, not the fully resolved host path.

Study notes:
- `readonly` is duplicated as a bool even though `access_mode` exists; the server uses both for sysfs and write-count accounting.

## `sources/bpf-next/drivers/block/rnull/Kconfig`
Purpose: Kconfig entry for the Rust null block driver.

Important symbols/configuration:
- `config BLK_DEV_RUST_NULL`
- `tristate`, depends on `RUST && CONFIGFS_FS`.

Dependencies:
- Rust-for-Linux support and configfs.

Integration role:
- Enables building the Rust module that is configured dynamically through configfs.

Risks:
- Marked experimental.
- Help text says “virutal” devices; typo only, no functional effect.

Study notes:
- Dependency on `CONFIGFS_FS` matches the implementation’s configfs-only control surface.

## `sources/bpf-next/drivers/block/rnull/Makefile`
Purpose: build wiring for the Rust null block driver.

Important symbols/configuration:
- `obj-$(CONFIG_BLK_DEV_RUST_NULL) += rnull_mod.o`
- `rnull_mod-y := rnull.o`

Dependencies:
- Kconfig symbol `CONFIG_BLK_DEV_RUST_NULL`.
- Rust object compilation pipeline that emits `rnull.o`.

Integration role:
- Registers the module object name `rnull_mod`.

Risks:
- Very small file; correctness depends on Rust build integration elsewhere.

Study notes:
- The Rust source module name in `module!` matches the built object/module naming.

## `sources/bpf-next/drivers/block/rnull/configfs.rs`
Purpose: configfs control plane for the Rust null block driver, roughly mirroring `null_blk`-style runtime configuration.

Important symbols/configuration:
- `subsystem()` creates configfs subsystem `rnull`.
- Top-level `features` attribute advertises configurable fields: `blocksize,size,rotational,irqmode`.
- `DeviceConfig` child groups expose attributes:
  - `power`
  - `blocksize`
  - `rotational`
  - `size`
  - `irqmode`
- `IRQMode` enum: `None` or `Soft`.
- `DeviceConfigInner` stores pending/live configuration and optional `GenDisk<NullBlkDevice>`.

Dependencies:
- Rust kernel configfs API/macros, `GenDiskBuilder`, mutexes, string parsing helpers.
- `NullBlkDevice::new()` from `rnull.rs`.

Integration role:
- Sole userspace-facing management API for the Rust driver.
- Powering on instantiates a `GenDisk`; powering off drops it.

Risks:
- Attribute stores reject mutation while powered (`EBUSY`), so device reconfiguration requires explicit power cycling.
- `capacity_mib` accepts any parsed `u64`; no explicit upper-bound validation is visible here.
- `IRQMode` currently only supports two numeric values exposed as `"0"`/`"1"`.

Study notes:
- The implementation keeps the mutex inside the pinned data because of a noted pin-init coercion limitation.
- `power` toggling is idempotent: repeated same-state writes do nothing.
- `blocksize` validation delegates to `GenDiskBuilder::validate_block_size()`.

## `sources/bpf-next/drivers/block/rnull/rnull.rs`
Purpose: Rust null block device implementation using blk-mq and the configfs control layer from `configfs.rs`.

Important symbols/configuration:
- `module!` declares module `rnull_mod`.
- `NullBlkModule` owns the pinned configfs subsystem.
- `NullBlkDevice::new()` builds a single-queue, depth-256 tag set and a `GenDisk`.
- `QueueData` carries `irq_mode`.
- `Operations for NullBlkDevice` implements `queue_rq`, `commit_rqs`, and `complete`.

Dependencies:
- Rust kernel block APIs: `TagSet`, `GenDiskBuilder`, mq `Operations`.
- Configfs subsystem provided by sibling module.

Integration role:
- Data-path half of the Rust null driver: configuration arrives through configfs, then `NullBlkDevice::new()` materializes a disk and request queue.
- Completion behavior changes with `IRQMode`:
  - `None`: end request inline.
  - `Soft`: defer via `complete()` callback.

Risks:
- Tag set is hard-coded to one HW queue / queue depth 256 / one map; scalability is intentionally minimal.
- `end_ok(...).expect(...)` treats failure as fatal logic error, which is consistent with comments but unforgiving if invariants change.
- Capacity uses `capacity_mib << (20 - block::SECTOR_SHIFT)`; correctness depends on `SECTOR_SHIFT` semantics staying the standard 9.

Study notes:
- `queue_rq` always succeeds logically and does no data storage, matching null block semantics.
- `commit_rqs` is intentionally empty.

## `sources/bpf-next/drivers/block/sunvdc.c`
Purpose: Sun LDOM virtual disk client driver using VIO/LDC transport to expose hypervisor-backed virtual disks as Linux block devices.

Important symbols/configuration:
- Driver/module identity: `DRV_MODULE_NAME "sunvdc"`, version `1.2`.
- Ring sizing/constants: `VDC_TX_RING_SIZE 512`, `MAX_XFER_BLKS`, `MAX_RING_COOKIES`, retries/timeouts.
- Core object `struct vdc_port` contains VIO state, `gendisk`, ring bookkeeping, geometry/capability metadata, and blk-mq tag set.
- Handshake/version logic via `vdc_versions[]`, `vdc_send_attr()`, `vdc_handle_attr()`.
- Request path: `vdc_queue_rq()` -> `__send_request()` -> `__vdc_tx_trigger()`.
- Generic control requests: `generic_request()` for flush, WCE, VTOC, disk geometry, etc.
- Reset/recovery: `vdc_ldc_reset`, delayed reset timer, requeue inflight requests.

Dependencies:
- SPARC VIO/LDC infrastructure, block layer, CD-ROM ioctls for virtual optical media.

Integration role:
- Hypervisor transport client translating blk-mq requests into VIO descriptor-ring operations.
- Negotiates disk capabilities during handshake and then creates the disk node.

Risks:
- Transport/ring management is highly stateful and architecture-specific.
- Several paths rely on shared-memory ordering and explicit `wmb()` before peer-visible descriptor state changes.
- `vdc_nack()` is a stub, so negative data-path acknowledgments appear unimplemented here.
- Queue stop/restart depends on ring occupancy thresholds; exhaustion handling is manual.

Study notes:
- Optical-media support is surfaced through `CDROM_GET_CAPABILITY`/`CDROMMULTISESSION` only when vdisk media type indicates CD/DVD.
- `probe_disk()` falls back to `VD_OP_GET_DISKGEOM` for older protocol versions.
- MP-group handling avoids probing duplicate ports belonging to the same multipath group.

## `sources/bpf-next/drivers/block/swim.c`
Purpose: Macintosh 68k SWIM floppy controller driver with blk-mq read support and low-level hardware control.

Important symbols/configuration:
- Hardware register overlays: `struct swim`, `struct iwm`.
- Physical/media state in `struct floppy_state`; controller state in `struct swim_priv`.
- Hardware actions/selectors/macros for stepping, motor, eject, mode switching.
- Request path: `swim_queue_rq()` serializes on controller spinlock and only services reads.
- Geometry setup via `floppy_type[]`, `setup_medium()`, `get_floppy_geometry()`.
- Assembly helpers declared extern: `swim_read_sector_header`, `swim_read_sector_data`.

Dependencies:
- Macintosh VIA helpers, platform resources, block layer, and accompanying `swim_asm.S`.

Integration role:
- Legacy floppy block driver tightly coupled to timing-sensitive controller behavior and external assembly routines.
- Exposes up to two `fd*` disks.

Risks:
- Write requests are rejected outright in `swim_queue_rq()`.
- Driver assumes 512-byte sectors in `floppy_read_sectors()`.
- Hardware timing and polling loops are pervasive; little abstraction exists.
- Disk/media state is mutable and partly probed lazily on open/eject.

Study notes:
- `swim_probe()` toggles controller mode and verifies SWIM presence before allocating driver state.
- `floppy_open()` powers the motor, configures MFM mode, and may refresh medium geometry if previously ejected.
- Registration uses `FLOPPY_MAJOR` and removable/no-part flags.

## `sources/bpf-next/drivers/block/swim3.c`
Purpose: Power Mac SWIM3 floppy controller driver with interrupt-driven DMA transfers and explicit internal state machine.

Important symbols/configuration:
- State enum `swim_state`: `idle`, `locating`, `seeking`, `settling`, `do_transfer`, `jogging`, `available`, `revalidating`, `ejecting`.
- Core per-drive object `struct floppy_state` holds MMIO/DMA regs, IRQs, geometry, timers, waitqueue, current request, and tag set.
- Request path: `swim3_queue_rq()` computes CHS, sets state, and calls `act()`.
- State machine helpers: `act()`, `scan_track()`, `seek_track()`, `setup_transfer()`.
- Timeout handlers: `scan_timeout`, `seek_timeout`, `settle_timeout`, `xfer_timeout`.
- IRQ path: `swim3_interrupt()` advances state and completes/retries requests.
- Media/eject/open/ioctl handling similar in spirit to `swim.c` but much more elaborate.

Dependencies:
- PowerMac `macio`, DBDMA, media bay APIs, block layer, timers/IRQs.

Integration role:
- Full asynchronous floppy driver: blk-mq front end, SWIM3/MMIO controller state machine, and DMA engine integration.
- Supports removable-media semantics and media-bay events.

Risks:
- State machine complexity is high; correctness depends on careful ordering between timer, IRQ, and request lifecycle.
- Several legacy assumptions are hard-coded: 1.44MB geometry, one-sector write DMA setup, track/head calculations.
- Uses architecture-specific physical/bus address translation hack `swim3_phys_to_bus()` with `PCI_DRAM_OFFSET`.
- Error recovery retries up to five times and then fails requests.

Study notes:
- `grab_drive()` / `release_drive()` serialize exclusive controller use across opens, revalidation, and eject.
- `setup_transfer()` programs DBDMA differently for read vs write, including preamble/postamble emission for writes.
- `swim3_attach()` registers `fd*` disks and only unregisters block major when the first attach path fails before any live devices remain.

## `sources/bpf-next/drivers/block/swim_asm.S`
Purpose: 68k assembly helpers for SWIM floppy sector-header and sector-data reads where precise timing is required.

Important symbols/configuration:
- Exported entry points: `swim_read_sector_header`, `swim_read_sector_data`.
- Internal helpers: `mfm_read_addrmark`, `mfm_read_data`.
- Constants define register offsets, structure field offsets, retry/time values, and fixed `sector_size = 512`.
- Embedded address/data mark byte patterns for MFM decoding.

Dependencies:
- Called from `swim.c`.
- Assumes exact memory-mapped register layout from the C `struct swim`.

Integration role:
- Low-level decoder used during sector scanning/reads; the C driver handles higher-level seek/head/media logic.

Risks:
- Hard-coded timing/retry constants and register offsets make this extremely hardware- and ABI-sensitive.
- Returns `-1` on many timeout/error conditions; callers must interpret partial/no data carefully.
- Fixed 512-byte sector assumption is baked into the data path.

Study notes:
- Both routines temporarily program SWIM mode registers before waiting for address/data marks.
- `mfm_read_data` returns the number of bytes read, not just success/failure, and consumes CRC bytes after payload.
