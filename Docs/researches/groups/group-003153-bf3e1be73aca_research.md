## `sources/bpf-next/drivers/s390/block/dasd_genhd.c`
- Purpose: owns DASD `gendisk` lifecycle, block major registration, disk naming, and partition scan/teardown.
- Important symbols/config: module params `queue_depth` and `nr_hw_queues`; `dasd_name_format`; `dasd_gendisk_alloc/free`; `dasd_scan_partitions`; `dasd_destroy_partitions`; static major `DASD_MAJOR`.
- Dependencies/integration: binds `struct dasd_block` to blk-mq via `dasd_mq_ops`, `blk_mq_alloc_tag_set`, `blk_mq_alloc_disk`; attaches `dasd_device_operations`; links `gendisk` back to `dasd_device` with `dasd_add_link_to_gendisk`.
- Risks/study notes: device index is capped by `DASD_PER_MAJOR`; partition scan intentionally keeps `bdev_file` open until `dasd_destroy_partitions`, so offline handling depends on that paired lifecycle; disk naming fails hard on buffer exhaustion.

## `sources/bpf-next/drivers/s390/block/dasd_int.h`
- Purpose: central private header for the DASD stack; defines driver state machine, core structs, inline helpers, callback ABI, flags, and exported internal APIs.
- Important symbols/config: `struct dasd_ccw_req`, `struct dasd_discipline`, `struct dasd_device`, `struct dasd_block`; state constants `DASD_STATE_*`; request status/flag bits; path-state helpers; chunk allocator helpers; debug macros `DBF_*`.
- Dependencies/integration: spans block layer, ccw I/O, s390 debug, ERP, ioctl/proc/gendisk/devmap subsystems; discipline callbacks are the main polymorphic interface between common DASD logic and device-format-specific code.
- Risks/study notes: this header is effectively an internal ABI, so callback/flag mismatches can break the whole driver; chunk management and path helpers are manual and pointer-sensitive; many inlines assume valid device/path pointers and exactly 8 channel paths.

## `sources/bpf-next/drivers/s390/block/dasd_ioctl.c`
- Purpose: implements DASD block ioctls for enable/disable, quiesce/resume, abort/allow I/O, formatting, info queries, profiling, CMF access, ESE space release, and copy-pair swap.
- Important symbols/config: `dasd_ioctl`; helpers such as `dasd_ioctl_disable`, `dasd_ioctl_format`, `dasd_ioctl_information`, `dasd_set_read_only`, `dasd_biodasdinfo`; command handling for `BIODASD*` and `DASDAPIVER`.
- Dependencies/integration: depends on `dasd_device_from_gendisk`, discipline methods like `format_device`, `check_device_format`, `fill_info`, `copy_pair_swap`, block queue state, and CAP_SYS_ADMIN checks.
- Risks/study notes: `__dasd_ioctl_information` hides the partition-scan open from user-visible `open_count`; formatting mutates inode `i_blkbits` directly to keep later re-enable sane; visible bug risk in `dasd_release_space`: `if (!device->discipline->is_ese && !device->discipline->is_ese(device))` can dereference a NULL callback.

## `sources/bpf-next/drivers/s390/block/dasd_proc.c`
- Purpose: exposes `/proc/dasd/devices` and `/proc/dasd/statistics`.
- Important symbols/config: seq-file iterator `dasd_devices_*`; profile toggles `dasd_stats_all_block_on/off/reset`; proc write parser accepts `set on`, `set off`, and `reset`.
- Dependencies/integration: reads live `dasd_device`/`dasd_block` state via `dasd_device_from_devindex`; uses global/profile data guarded by spinlocks; gated profiling behavior under `CONFIG_DASD_PROFILE`.
- Risks/study notes: device/statistics walks are O(`dasd_max_devindex`); proc write parsing is intentionally small/simple and rejects anything else; statistics text is compiled out cleanly when profiling is disabled.

## `sources/bpf-next/drivers/s390/block/dcssblk.c`
- Purpose: block driver that exposes DCSS memory segments as block devices, with optional DAX when alignment permits.
- Important symbols/config: module param `segments`; sysfs attributes `add`, `remove`, `shared`, `save`, `seglist`; core structs `dcssblk_dev_info` and `segment_info`; `dcssblk_submit_bio`; DAX ops via `dcssblk_dax_ops`.
- Dependencies/integration: integrates with `segment_load/modify_shared/unload/save` from `asm/extmem.h`, blk layer `blk_alloc_disk`, sysfs/device model, and dev_pagemap/DAX plumbing.
- Risks/study notes: I/O requires 4K/page alignment and bypasses normal request-merging by doing direct `memcpy` to/from `__va(start)`; shared/exclusive mode changes can forcibly remove the device on failure; minor allocation is a linear search across all minors; multi-segment devices must be contiguous and type-compatible.

## `sources/bpf-next/drivers/s390/block/scm_blk.c`
- Purpose: blk-mq front-end for s390 Storage Class Memory, batching multiple requests into one EADM AOB operation.
- Important symbols/config: module params `nr_requests` and `nr_requests_per_io`; global request pool `inactive_requests`; `scm_request_prepare/start/requeue/finish`; `scm_blk_request`; `scm_blk_dev_setup`.
- Dependencies/integration: depends on `asm/eadm.h` AOB/MSB/AIDAW structures, blk-mq, mempool-backed AIDAW allocation, and `scm_drv.c` for device registration/IRQ completion.
- Risks/study notes: visible device-name cap is 702 disks (`scma..scmzz`); batching logic is sensitive to `nr_requests_per_io <= 64`; write-prohibit transitions requeue in-flight work; in the visible code `bdev->rq` is never initialized before `blk_mq_kick_requeue_list(bdev->rq)`.

## `sources/bpf-next/drivers/s390/block/scm_blk.h`
- Purpose: shared definitions for the SCM block driver and its SCM bus wrapper.
- Important symbols/config: `struct scm_blk_dev`, `struct scm_request`, `SCM_NR_PARTS`, `SCM_QUEUE_DELAY`, `to_aobrq`, logging helpers `SCM_LOG*`.
- Dependencies/integration: couples blk-mq state with `struct scm_device` and EADM AOB/AIDAW types; declares the entry points used by `scm_drv.c`.
- Risks/study notes: header exposes driver-private fields like `rq` and `finished_requests`; consumers must keep these in sync with the implementation or requeue/completion paths will drift.

## `sources/bpf-next/drivers/s390/block/scm_drv.c`
- Purpose: SCM bus driver wrapper that probes/removes SCM devices and forwards availability/change events into the block layer.
- Important symbols/config: `scm_probe`, `scm_remove`, `scm_notify`, global `scm_drv`, exported `scm_drv_init/cleanup`.
- Dependencies/integration: sits between the SCM core driver API (`scm_driver_register`) and `scm_blk_dev_setup/cleanup`; uses `dev_set_drvdata` to attach `struct scm_blk_dev`.
- Risks/study notes: `SCM_CHANGE` only logs and does not revalidate geometry or limits; `SCM_AVAIL` only clears write-prohibit state; probe rejects anything not already `OP_STATE_GOOD`.

## `sources/bpf-next/drivers/s390/char/Kconfig`
- Purpose: Kconfig menu for s390 character-device drivers.
- Important symbols/config: options for `TN3270`, `TN3215`, `SCLP_*`, `HMC_DRV`, `S390_UV_UAPI`, `S390_TAPE`, `VMLOGRDR`, `VMCP`, `MONREADER`, `MONWRITER`, `S390_VMUR`; derived `CCW_CONSOLE`; `VMCP_CMA_SIZE`.
- Dependencies/integration: captures build-time dependencies on `S390`, `CCW`, `TTY`, `IUCV`, `PCI`, and selects helpers like `CRC16` and `CMA`.
- Risks/study notes: several console options are only meaningful when built-in; many defaults are `y`/`m`, so these drivers are intended to be widely present on s390 builds.

## `sources/bpf-next/drivers/s390/char/Makefile`
- Purpose: build wiring for s390 character drivers and related module/object composition.
- Important symbols/config: special flags for `sclp_early_core.o` disable tracing/instrumentation and add `-D__NO_FORTIFY`; object lists for raw/console 3270, 3215, SCLP, tape, VM, UV, HMC, crash-dump pieces.
- Dependencies/integration: ties Kconfig symbols to objects/modules; groups multi-object modules like `tape_s390.o` and `hmcdrv.o`.
- Risks/study notes: `sclp_early_core.o` is intentionally built outside several hardening/observability paths, which is expected for early boot but relevant when debugging or auditing.

## `sources/bpf-next/drivers/s390/char/con3215.c`
- Purpose: tty and optional console driver for 3215 line-mode terminals.
- Important symbols/config: `raw3215_info`/`raw3215_req`; buffer sizes and state flags; CCW builders `raw3215_mk_read_req` and `raw3215_mk_write_req`; IRQ handler `raw3215_irq`; console drop policy `con3215_drop` via early param and driver sysfs attribute.
- Dependencies/integration: uses CCW device I/O, tty core, console registration, EBCDIC conversion, and `ctrlchar_handle` for `^C/^D/^Z`/SysRq processing.
- Risks/study notes: design is single-device (`NR_3215 == 1`); output can be dropped under pressure to avoid blocking; manual ring-buffer, timer, and request-freelist logic is concurrency-heavy; `raw3215_shutdown` setting `tty_port_initialized(..., true)` is surprising and worth verifying.

## `sources/bpf-next/drivers/s390/char/con3270.c`
- Purpose: tty and optional console driver for 3270 terminals, translating tty streams into 3270 screen updates with history, prompt, keyboard, and escape-sequence handling.
- Important symbols/config: `struct tty3270`; timer-driven `tty3270_update`; raw3270 view callbacks; recall/history buffers; ANSI-like parser in `tty3270_escape_sequence`; console path `con3270_*`.
- Dependencies/integration: built on `raw3270`, `keyboard`, tty core, console core, tasklets, timers, notifier chains, and EBCDIC conversion.
- Risks/study notes: this is a dense async state machine with timers, tasklets, request callbacks, and view locking; visible cleanup bug risk because `tty3270_alloc_view` allocates `readpartreq` but `tty3270_free_view` does not free it; failure cleanup in `tty3270_resize` frees only `new_rows` lines, not the rounded allocation count.

## `sources/bpf-next/drivers/s390/char/ctrlchar.c`
- Purpose: shared handler for control-style console input prefixes like `^c`, `^d`, `^z`, and optional SysRq `^-x`.
- Important symbols/config: `ctrlchar_handle`; `schedule_sysrq_work`; global `ctrlchar_sysrq` under `CONFIG_MAGIC_SYSRQ`.
- Dependencies/integration: used by terminal drivers after ASCII conversion; maps to tty termios control chars via `INTR_CHAR`, `EOF_CHAR`, `SUSP_CHAR`; SysRq is deferred to workqueue context.
- Risks/study notes: SysRq path is explicitly marked “racy” and uses a shared static work item; only 2- or 3-byte control sequences are recognized.

## `sources/bpf-next/drivers/s390/char/ctrlchar.h`
- Purpose: interface header for shared control-character handling.
- Important symbols/config: `ctrlchar_handle`; tag constants `CTRLCHAR_NONE`, `CTRLCHAR_CTRL`, `CTRLCHAR_SYSRQ`, `CTRLCHAR_MASK`; `struct sysrq_work` under `CONFIG_MAGIC_SYSRQ`.
- Dependencies/integration: depends on tty/sysrq/workqueue headers; callers inspect the tagged high bits to distinguish ordinary returned chars from handler directives.
- Risks/study notes: return-value encoding is compact but easy to misuse if callers forget to mask off `CTRLCHAR_MASK`.

## `sources/bpf-next/drivers/s390/char/defkeymap.c`
- Purpose: autogenerated compiled keymap tables for s390/3270 keyboard handling.
- Important symbols/config: `ebc_plain_map`, `shift_map`, `ctrl_map`, `shift_ctrl_map`, `ebc_key_maps`, function-string tables, accent table.
- Dependencies/integration: consumed by the keyboard subsystem via `keyboard.h`; mirrors `defkeymap.map`.
- Risks/study notes: generated artifact, so manual edits are not durable; some function slots are intentionally `NULL` because the source map leaves F21-F24 undefined.

## `sources/bpf-next/drivers/s390/char/defkeymap.map`
- Purpose: human-readable source map used to generate `defkeymap.c`.
- Important symbols/config: declares active keymaps `0-1,4-5`, EBCDIC codepage-037 key bindings, control/shift-control AID mappings, function-string escape sequences, and compose rules for `^c/^d/^z`.
- Dependencies/integration: fed through `loadkeys --mktable`; semantically aligned with the 3270 keyboard driver and `ctrlchar`.
- Risks/study notes: authoritative source for the generated C file; comments already note missing F21-F24 strings.

## `sources/bpf-next/drivers/s390/char/diag_ftp.c`
- Purpose: implements z/VM DIAGNOSE `0x2C4`-based HMC/SE FTP services with async external-interrupt completion.
- Important symbols/config: packed parameter block `struct diag_ftp_ldfpl`; `diag_ftp_2c4`; `diag_ftp_cmd`; external IRQ handler `diag_ftp_handler`; startup/shutdown registration.
- Dependencies/integration: uses inline s390 `diag` assembly, external IRQ registration, DMA/real addresses, completions, and higher-level `hmcdrv_ftp` command specs.
- Risks/study notes: file-level state (`diag_ftp_rx_complete`, `diag_ftp_subcode`) makes the implementation non-reentrant by construction; transfer wait is unconditional with no cancel/timeout path once started.

## `sources/bpf-next/drivers/s390/char/diag_ftp.h`
- Purpose: public internal header for the DIAG-based FTP backend.
- Important symbols/config: prototypes `diag_ftp_startup`, `diag_ftp_shutdown`, `diag_ftp_cmd`.
- Dependencies/integration: consumed by the HMC drive stack as one transport backend; header comment explicitly documents non-reentrancy.
- Risks/study notes: callers must serialize access themselves.

## `sources/bpf-next/drivers/s390/char/fs3270.c`
- Purpose: fullscreen 3270 character device layered on `raw3270`, giving userspace direct read/write/ioctl access to a fullscreen terminal view.
- Important symbols/config: `struct fs3270`; raw3270 view callbacks; `fs3270_do_io`; activation/deactivation save-and-restore via `TC_EWRITEA` and `TC_RDBUF`; file ops `fs3270_read/write/ioctl/open/close`.
- Dependencies/integration: relies on `raw3270`, IDAL buffers, `class3270`, and `IBM_FS3270_MAJOR`; multiplexes minor 0 through the current 3270 tty.
- Risks/study notes: fullscreen ownership is exclusive per minor; failures during save/restore send `SIGHUP` to the owning process; initialization and activation ordering matter because normal I/O waits on `fs3270_working()`.

## `sources/bpf-next/drivers/s390/char/hmcdrv_cache.c`
- Purpose: optional read/cache layer for HMC drive FTP operations, mainly `DIR`, `NLIST`, and `GET`.
- Important symbols/config: singleton `hmcdrv_cache_file`; `hmcdrv_cache_get`, `hmcdrv_cache_do`, `hmcdrv_cache_cmd`; startup/shutdown allocate/free page-backed cache content.
- Dependencies/integration: wraps a lower-level transfer callback of type `hmcdrv_cache_ftpfunc`; keyed by FTP command, filename, offset, timeout, and cached file size.
- Risks/study notes: only one cached file/command exists at a time; cache is invalidated on writes or read errors; content caching only happens when the configured cache buffer is at least as large as the requested transfer.

## `sources/bpf-next/drivers/s390/char/hmcdrv_cache.h`
- Purpose: header for the HMC drive cache wrapper.
- Important symbols/config: default size `HMCDRV_CACHE_SIZE_DFLT`; callback typedef `hmcdrv_cache_ftpfunc`; cache API prototypes.
- Dependencies/integration: shared by HMC drive transport code and cache-aware frontend code.
- Risks/study notes: API shape reinforces the single-wrapper design rather than a generic cache subsystem.

## `sources/bpf-next/drivers/s390/char/hmcdrv_dev.c`
- Purpose: misc char device `/dev/hmcdrv` that exposes HMC drive FTP as a stateful read/write/lseek interface.
- Important symbols/config: file ops `open`, `llseek`, `release`, `read`, `write`; `SEEK_END` clears the remembered FTP command; first write stores the ASCII command, subsequent reads/writes perform data transfer; retry loop on `-EBUSY`.
- Dependencies/integration: depends on `hmcdrv_ftp_startup/shutdown/cmd`, miscdevice registration, module refcounting, and userspace buffer helpers.
- Risks/study notes: interface is intentionally stateful and nonstandard; `O_RDONLY` and `O_NONBLOCK` are rejected; one open file stores command state in `private_data`, so command/data sequencing errors show up as `-EBADF`.

## `sources/bpf-next/drivers/s390/char/hmcdrv_dev.h`
- Purpose: header for the HMC drive misc-device frontend.
- Important symbols/config: `hmcdrv_dev_init` and `hmcdrv_dev_exit`.
- Dependencies/integration: consumed by the HMC drive module init/exit path.
- Risks/study notes: minimal header; all behavior lives in the `.c` file.
