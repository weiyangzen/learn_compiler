## `sources/bpf-next/drivers/s390/char/sclp_tty.c`
- Purpose: line-mode SCLP tty driver for a single s390 terminal, with static global state for open/close, buffered output, and parsed input delivery into the tty layer.
- Important symbols/config: `sclp_tty_pages`/`sclp_tty_outqueue`/`sclp_ttybuf` implement page-backed output buffering; `sclp_tty_timer` flushes partial lines; `sclp_tty_input()` and the `sclp_eval_*()` chain parse incoming GDS/SCLP message vectors, handle control chars, case switching, EBCDIC conversion, then push into `tty_port`.
- Dependencies/integration/risks/study notes: depends on `sclp`, `sclp_rw`, `ctrlchar`, tty core, and SCLP event registration; output emission is serialized with `sclp_tty_lock` and callback-driven completion; visible risks are heavy reliance on global mutable state, magic protocol constants (`0x30`, `CASE_DELIMITER`), and incomplete init unwind paths after page allocation/registration failures.

## `sources/bpf-next/drivers/s390/char/sclp_tty.h`
- Purpose: tiny interface header exporting the singleton tty driver pointer.
- Important symbols/config: `extern struct tty_driver *sclp_tty_driver;`.
- Dependencies/integration/risks/study notes: ties other SCLP/console code to the registered tty instance; no policy or logic here.

## `sources/bpf-next/drivers/s390/char/sclp_vt220.c`
- Purpose: VT220-style SCLP tty driver, with optional console support and a separate output path from line mode.
- Important symbols/config: per-page `struct sclp_vt220_request`, queue state (`sclp_vt220_empty`, `sclp_vt220_outqueue`, `sclp_vt220_queue_running`), delayed coalescing via `sclp_vt220_timer`, and optional console hooks under `CONFIG_SCLP_VT220_CONSOLE`; input handles session markers and optional magic SysRq via `CTRL-O`.
- Dependencies/integration/risks/study notes: integrates with SCLP send/receive registration, tty core, panic/reboot notifiers, and console registration; queue draining and retry logic are callback-driven and hand-rolled; visible risks are message dropping when `sclp_console_drop` is enabled, subtle shared init counting between tty/console paths, and a lot of state transitions guarded only by one global spinlock.

## `sources/bpf-next/drivers/s390/char/tape.h`
- Purpose: central tape-driver contract header defining device state, request state, discipline callbacks, debug macros, and CCW builder helpers.
- Important symbols/config: `struct tape_request`, `struct tape_device`, `struct tape_discipline`, enums `tape_state`, `tape_medium_state`, `tape_op`, and inline CCW constructors like `tape_ccw_cc()` / `tape_ccw_end_idal()`.
- Dependencies/integration/risks/study notes: depends on ccw, idal, mtio, timers, workqueues, and the s390 debug feature; this is the ABI between `tape_core`, `tape_std`, device disciplines, and frontends; study the request lifecycle and `request->callback` conventions first, since almost every file builds on them.

## `sources/bpf-next/drivers/s390/char/tape_3490.c`
- Purpose: 3490-specific tape discipline implementing setup/cleanup, interrupt/error handling, medium sense, and device-specific `mtop` operations.
- Important symbols/config: `tape_3490_unit_check()` is the large sense/ERP decoder; `tape_3490_irq()` is the discipline IRQ entry; `tape_3490_mtop[]` maps Linux tape ops to discipline handlers; `tape_3490_driver` registers the ccw device IDs.
- Dependencies/integration/risks/study notes: depends on `tape_core`, `tape_std`, sense-bit definitions in `tape_std.h`, workqueues for deferred medium sense, and ccw driver registration; main risk is maintainability of the large hand-coded sense table with many magic ERPA values and operation-specific branches; good study path is setup -> medium sense -> irq -> ERP helpers -> `mtop` table.

## `sources/bpf-next/drivers/s390/char/tape_char.c`
- Purpose: character-device frontend for tape devices, exposing read/write/ioctl/open/release over the discipline/core request machinery.
- Important symbols/config: `tapechar_setup_device()` registers two minors per tape (`nt...` non-rewinding and `rt...` rewinding); `tapechar_read()` / `tapechar_write()` marshal IDAL buffers around discipline-built CCW requests; `__tapechar_ioctl()` handles `MTIOCTOP`, `MTIOCPOS`, and `MTIOCGET`.
- Dependencies/integration/risks/study notes: depends on `tape_core`, `tape_std`, `tape_class`, IDAL helpers, and Linux tape ioctl structs; write-side correctness depends on `required_tapemarks` bookkeeping and minor-number semantics in release; visible risk is tight coupling to assumed CCW chain layout and residual-count handling.

## `sources/bpf-next/drivers/s390/char/tape_class.c`
- Purpose: helper layer to create/remove tape class devices, their cdevs, and sysfs links.
- Important symbols/config: `register_tape_dev()` allocates `struct tape_class_device`, adds a `cdev`, creates the class device, and links it back to the physical device; `unregister_tape_dev()` reverses that.
- Dependencies/integration/risks/study notes: integrates `tapechar_*` with generic driver core/class/cdev APIs; sanitizes `/` to `!` in names before sysfs exposure; failure unwinding is explicit and worth checking if modifying registration order.

## `sources/bpf-next/drivers/s390/char/tape_class.h`
- Purpose: declarations and small data structure for the tape class helper layer.
- Important symbols/config: `struct tape_class_device`, `TAPECLASS_NAME_LEN`, registration prototypes.
- Dependencies/integration/risks/study notes: comments define the intended class-device contract; visible inconsistency is the last parameter name in the prototype/comments (`node_name`) vs implementation usage as a mode/link name.

## `sources/bpf-next/drivers/s390/char/tape_core.c`
- Purpose: tape subsystem core for device lifetime, sysfs attributes, request queueing, synchronous/asynchronous I/O, interrupt dispatch, state changes, and module init/exit.
- Important symbols/config: global `tape_device_list`, `tape_assign_minor()`/`tape_remove_minor()`, `tape_generic_probe()`/`online()`/`offline()`/`remove()`, request execution path `tape_do_io*()` -> `__tape_start_request()` -> `__tape_do_irq()`, and long-busy handling via `lb_timeout`.
- Dependencies/integration/risks/study notes: this is the hub for `tape_char`, `tape_std`, and discipline modules; visible risks are high concurrency complexity, callback-null used as a completion sentinel, and brittle list/refcount interactions on removal/cancel paths. Two noteworthy code-study flags: `tape_assign_minor()` uses `tmp` after iteration in a way that deserves verification on empty lists, and `tape_init()` ignores return codes from several sub-inits.

## `sources/bpf-next/drivers/s390/char/tape_proc.c`
- Purpose: `/proc/tapedevices` seqfile view over registered tape devices.
- Important symbols/config: `tape_proc_show()` formats device identity, block size, state, current op, and medium state; `tape_proc_seq` iterates over a fixed minor-index space.
- Dependencies/integration/risks/study notes: depends on `tape_find_device()`, `tape_state_verbose`, `tape_op_verbose`, and ccw device locks; it is read-only observability glue, not a control path; fixed iteration over `256 / TAPE_MINORS_PER_DEV` reflects the minor-allocation model from core.

## `sources/bpf-next/drivers/s390/char/tape_std.c`
- Purpose: shared “standard” tape operations for IBM tape devices: assign/unassign, mtop implementations, block read/write request builders, and end-of-volume handling.
- Important symbols/config: `tape_std_assign()` with timeout/cancel logic, `tape_std_terminate_write()`, the many `tape_std_mt*()` commands, and `tape_std_read_block()` / `tape_std_write_block()` which build IDAL-backed CCW chains.
- Dependencies/integration/risks/study notes: depends on `tape_core`, `tape_std.h` command/sense constants, and IDAL buffers prepared by the frontend; recursive `tape_mtop()` composition is common here; visible risks are timeout/cancel corner cases, ignored/softened errors in some positioning commands, and the implicit assumption that `device->char_data.ibs` has already been sized correctly.

## `sources/bpf-next/drivers/s390/char/tape_std.h`
- Purpose: constants and prototypes for the shared standard tape command layer.
- Important symbols/config: CCW command bytes (`READ_FORWARD`, `WRITETAPEMARK`, `ASSIGN`, `MODE_SET_DB`, etc.), sense-bit masks, `MAX_BLOCKSIZE`, `enum s390_tape_type`.
- Dependencies/integration/risks/study notes: this header is the symbolic vocabulary used by both `tape_std.c` and device disciplines like `tape_3490.c`; it also declares interfaces consumed by frontends/core. One study note: `tape_std_read_backward()` is declared here but no implementation is visible in this subset.

## `sources/bpf-next/drivers/s390/char/uvdevice.c`
- Purpose: misc-device ioctl gateway that forwards selected Ultravisor calls from userspace to UV with basic kernel-side validation and copy-in/copy-out.
- Important symbols/config: `ioctl_nr_to_uvc_bit[]` maps ioctl numbers to UV call bits; `uvio_copy_and_check_ioctl()` validates the outer control block; per-command handlers implement attestation, add/list/lock/retrieve secret flows and populate `uv_rc`/`uv_rrc`.
- Dependencies/integration/risks/study notes: depends on `asm/uvdevice.h`, `asm/uv.h`, CPU feature gating, and UV call helpers like `uv_call_sched()`/`uv_list_secrets()`; the driver deliberately does minimal semantic validation beyond buffer sizes and reserved fields. Main risks are user-buffer choreography and the fact that UV command failures are surfaced as UV return codes rather than Linux errors.

## `sources/bpf-next/drivers/s390/char/vmcp.c`
- Purpose: misc device exposing z/VM CP diagnose-8 command execution with per-file-session response buffering.
- Important symbols/config: `struct vmcp_session`, optional CMA-backed response allocation (`vmcp_cma_reserve()`, `vmcp_response_alloc()`), `vmcp_write()` issuing `cpcmd()`, and ioctls `VMCP_GETCODE`/`VMCP_SETBUF`/`VMCP_GETSIZE`.
- Dependencies/integration/risks/study notes: depends on z/VM detection, CMA, `asm/cpcmd.h`, and CAP_SYS_ADMIN; response buffers are lazily allocated and sized by userspace within a bounded order. Visible risks are truncation/oversize behavior being largely left to `cpcmd()`, and the driver’s interface being command/response oriented rather than stream oriented.

## `sources/bpf-next/drivers/s390/char/vmlogrdr.c`
- Purpose: character driver for z/VM service records (`*LOGREC`, `*ACCOUNT`, `*SYMPTOM`) over IUCV, with optional automatic recording/purge management.
- Important symbols/config: per-service static `sys_ser[]` descriptors, IUCV callbacks updating `connection_established`, `iucv_path_severed`, and `receive_ready`, and sysfs knobs `autopurge`, `purge`, `autorecording`, `recording`.
- Dependencies/integration/risks/study notes: depends on IUCV, CP commands via `cpcmd()`, class/cdev registration, and VM-only execution; reads expose a custom framing scheme with total-length prefix plus `"EOR"` fence, and can splice oversized records across reads using `residual_length`. Risks are single-opener semantics per service, global waitqueues, and a lot of bottom-half/shared-state coordination.

## `sources/bpf-next/drivers/s390/char/vmur.c`
- Purpose: character driver for z/VM virtual unit-record devices (reader, punch, printer), using diagnose 0x14 for reads and CCW write programs for writes.
- Important symbols/config: `struct urdev`/`struct urfile`, minor-number-to-devno mapping, synchronous I/O via `do_ur_io()` and `ur_int_handler()`, and read/write split by device class (`DEV_CLASS_UR_I` vs `DEV_CLASS_UR_O`).
- Dependencies/integration/risks/study notes: integrates ccw driver probing/online/offline with a separate char-device namespace, and uses `diag210`/`diag14` plus device attributes like `reclen`; writer path requires `count % reclen == 0` and caps a single I/O at 511 records. Risks are open serialization complexity, class-dependent behavior hidden behind diagnose calls, and dependence on exact spool/record formats.

## `sources/bpf-next/drivers/s390/char/vmur.h`
- Purpose: shared declarations for the vmur driver.
- Important symbols/config: device-class constants, packed `struct file_control_block`, `struct urdev`, `struct urfile`, `NUM_MINORS`, `MAX_RECS_PER_IO`, `FILE_RECLEN_OFFSET`.
- Dependencies/integration/risks/study notes: this header encodes VM spool-file layout assumptions and the device/file objects used across probe/open/I/O code; the packed file-control-block fields and magic offset `4064` are ABI-sensitive study points.

## `sources/bpf-next/drivers/s390/char/zcore.c`
- Purpose: dump-time helper exposing HSA-backed memory/register access and re-IPL control for s390 dump kernels through debugfs.
- Important symbols/config: `memcpy_hsa_iter()` / `memcpy_hsa_kernel()` for HSA access, `zcore_reipl_init()` to recover and checksum the IPL parameter block, debugfs files `zcore/reipl` and `zcore/hsa`, and panic/reboot notifiers that release HSA.
- Dependencies/integration/risks/study notes: depends on SCLP SDIAS, dump IPL state, `diag308`, `os_info`, and lowcore/HSA layouts; this code only activates in dump environments and bails if `oldmem` is already active. Risks are immediate reboot side effects from writing `reipl`, shared single-page HSA staging via a global mutex, and careful checksum/address validation across HSA vs real memory.

## `sources/bpf-next/drivers/s390/cio/Makefile`
- Purpose: build composition for the s390 common-I/O subsystem and optional subcomponents.
- Important symbols/config: always-built core objects (`cio.o`, `css.o`, `ccw_device.o`, `trace.o`, etc.), grouped object lists for `qdio` and `vfio_ccw`, and config gates like `CONFIG_CHSC_SCH`, `CONFIG_QDIO`, `CONFIG_CCWGROUP`.
- Dependencies/integration/risks/study notes: `CFLAGS_trace.o` and `CFLAGS_vfio_ccw_trace.o` add `-I$(src)` so trace includes resolve; useful as a subsystem map before reading individual `cio` files.

## `sources/bpf-next/drivers/s390/cio/airq.c`
- Purpose: adapter-interrupt registration/dispatch plus generic interrupt-vector allocation utilities.
- Important symbols/config: `register_adapter_interrupt()` / `unregister_adapter_interrupt()`, per-ISC RCU-protected `airq_lists[]`, interrupt entry `do_airq_interrupt()`, and `airq_iv_*()` helpers for vector creation, allocation, freeing, and scanning.
- Dependencies/integration/risks/study notes: depends on ISC registration, thin interrupts, CIO DMA allocators, and a DMA pool for cacheline-sized vectors; handler dispatch is “poll vector bits then call handler” rather than one-handler-per-interrupt. Visible risk: `airq_iv_create()` reuses `size` for multiple allocations, so failure cleanup after later allocations deserves careful review for freeing the DMA vector with the original size.

## `sources/bpf-next/drivers/s390/cio/blacklist.c`
- Purpose: implements `cio_ignore=` kernel/proc blacklisting of ccw subchannels, including range parsing and `/proc/cio_ignore` control.
- Important symbols/config: bitmap storage `bl_dev[ssid][...]`, parser helpers `parse_busid()` / `blacklist_parse_parameters()`, keywords `all`, `ipldev`, `condev`, and proc write commands `add`, `free`, `purge`.
- Dependencies/integration/risks/study notes: integrates with IPL info, console device state, CSS evaluation, and ccw purge helpers; proc seq output collapses contiguous blacklisted ranges. The biggest visible study risk is that cssid is parsed but the blacklist bitmap and `is_blacklisted()` only key on `ssid` and `devno`, so CSSID distinctions appear to be discarded in this code.

## `sources/bpf-next/drivers/s390/cio/blacklist.h`
- Purpose: single-function header for blacklist lookup.
- Important symbols/config: `extern int is_blacklisted(int ssid, int devno);`.
- Dependencies/integration/risks/study notes: small interface used by validation paths elsewhere in `cio`.

## `sources/bpf-next/drivers/s390/cio/ccwgroup.c`
- Purpose: bus driver for grouping multiple ccw devices into one logical group device, with online/offline and ungroup lifecycle.
- Important symbols/config: `ccwgroup_set_online()` / `ccwgroup_set_offline()`, sysfs attributes `online` and `ungroup`, `ccwgroup_create_dev()` for parsing comma-separated slave bus IDs and registering the group, and notifier/workqueue-based teardown on driver unbind.
- Dependencies/integration/risks/study notes: depends on the ccw bus, sysfs links, device core, and a matching `struct ccwgroup_driver`; grouping requires slave devices to share the same underlying ccw driver and `driver_info`. Risks are concurrency around `onoff` and delayed ungroup, plus the visible parser only storing `ssid`/`devno` from bus IDs even though it parses cssid.
