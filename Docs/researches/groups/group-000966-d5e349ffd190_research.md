## `sources/bpf-next/block/fops.c`
- Purpose: implements core `struct file_operations` and `address_space_operations` for block special files via `def_blk_fops` and `def_blk_aops`.
- Important symbols: `blkdev_direct_IO()` chooses between `__blkdev_direct_IO_simple()`, `__blkdev_direct_IO_async()`, and multi-bio `__blkdev_direct_IO()`; `blkdev_open()`, `blkdev_read_iter()`, `blkdev_write_iter()`, `blkdev_fallocate()`, `blkdev_fsync()`, `blkdev_mmap_prepare()`, `file_to_blk_mode()`.
- Configuration split: `CONFIG_BUFFER_HEAD` selects legacy buffer-head read/writeback helpers; otherwise iomap-backed folio read/readahead/writeback is used through `blkdev_iomap_ops`.
- Dependencies: deep coupling to BIO/block layer (`bio_alloc_bioset`, `submit_bio*`, integrity metadata, write streams, `blkdev_issue_flush`, `blkdev_issue_zeroout`), inode/page-cache invalidation helpers, and io_uring command path (`blkdev_uring_cmd`).
- Integration role: this is the VFS-facing entry point for raw block device I/O, bridging buffered I/O, direct I/O, page-cache invalidation, metadata integrity, atomic write capability, and partition-size bounds.
- Risks/study notes: alignment checks are strict (`blkdev_dio_invalid()`); async DIO overloads `iocb->private`; NOWAIT multi-bio DIO deliberately falls back with `-EAGAIN`; write paths carefully truncate/reexpand iterators; atomic writes reject several mixed cases.

## `sources/bpf-next/block/genhd.c`
- Purpose: manages `gendisk` lifecycle, disk numbering, sysfs/procfs exposure, stats aggregation, partition rescans, and teardown.
- Important symbols: `set_capacity*()`, `__register_blkdev()/unregister_blkdev()`, `disk_scan_partitions()`, `device_add_disk()/add_disk_fwnode()`, `del_gendisk()`, `invalidate_disk()`, `__alloc_disk_node()`, `__blk_alloc_disk()`, `put_disk()`, `set_disk_ro()`, `inc_diskseq()`.
- Configuration: legacy module autoload hooks are behind `CONFIG_BLOCK_LEGACY_AUTOLOAD`; `/proc/diskstats` and `/proc/partitions` are under `CONFIG_PROC_FS`; extra sysfs groups depend on integrity and tracing configs.
- Dependencies: device core, runtime PM, BDI registration, queue registration, blk-mq locking, partition xarray `part_tbl`, rq-qos, throttling, trace/integrity subsystems.
- Integration role: central registration path from low-level drivers into the block subsystem; creates `disk_type`/`block_class` devices, emits uevents, and wires queue ownership/refcount semantics.
- Risks/study notes: add/remove ordering is subtle around queue drain/freeze, sysfs links, and partition dropping; hidden disks suppress user-visible device nodes; dynamic majors/minors must be freed on all error paths; stats are summed per-CPU and can transiently race.

## `sources/bpf-next/block/holder.c`
- Purpose: maintains sysfs holder/slave relationships between a holder disk and claimed underlying block devices.
- Important symbols: `bd_link_disk_holder()`, `bd_unlink_disk_holder()`, `bd_find_holder_disk()`, internal `struct bd_holder_disk`.
- Dependencies: uses `disk->slave_dir`, `bdev->bd_holder_dir`, `disk->slave_bdevs`, `disk->open_mutex`, and sysfs link helpers.
- Integration role: supports stacked block drivers such as DM by exposing `/sys/block/<holder>/slaves/*` and `/sys/block/<slave>/holders/*`.
- Risks/study notes: lifetime handling is manual via `kobject_get/put` because `del_gendisk()` drops the initial holder-dir ref; reference counting is per holder/slave pair; caller must already have claimed the slave device.

## `sources/bpf-next/block/ioctl.c`
- Purpose: implements generic block-device ioctls, compat ioctls, persistent reservation ioctls, and io_uring discard command support.
- Important symbols: `blkdev_ioctl()`, `compat_blkdev_ioctl()`, `blkdev_common_ioctl()`, `blkpg_do_ioctl()`, discard/secure-erase/zeroout helpers, PR helpers (`blkdev_pr_*`), `blkdev_uring_cmd()`.
- ABI-relevant pieces: compat structs for `BLKPG` and `HDIO_GETGEO`; supported ioctl command set includes sizing, discard, zones, tracing, crypto, PR, read-only, and re-read-partition operations.
- Dependencies: capability checks, user-copy helpers, queue limits, partition management (`bdev_add/del/resize_partition()`), tracing, blk-crypto, metadata integrity, io_uring task-work completion.
- Integration role: common control plane for block devices, with fallback to driver-specific `fops->ioctl` / `compat_ioctl`.
- Risks/study notes: many operations require writable open mode plus non-readonly media; byte-range validation is strict and block-size aligned; `blkdev_flushbuf()` conditionally delegates to holder sync hooks; io_uring discard intentionally returns `-EAGAIN` for multi-bio NOWAIT cases.

## `sources/bpf-next/block/ioprio.c`
- Purpose: implements `ioprio_set(2)` and `ioprio_get(2)` syscalls and validation for per-task I/O priority.
- Important symbols: `ioprio_check_cap()`, `SYSCALL_DEFINE3(ioprio_set, ...)`, `SYSCALL_DEFINE2(ioprio_get, ...)`, `get_task_ioprio()`, `get_task_raw_ioprio()`.
- Dependencies: task lookup by pid/pgrp/user, security hooks (`security_task_getioprio`), `set_task_ioprio()`, task list traversal, capability checks.
- Integration role: exposes userspace API that later influences scheduler behavior such as mq-deadline priority mapping.
- Risks/study notes: class `IOPRIO_CLASS_RT` requires elevated privilege; `ioprio_get(PROCESS)` preserves raw unset-vs-derived semantics, while group/user queries return the “best” priority seen; iteration holds RCU plus tasklist locks in different cases.

## `sources/bpf-next/block/kyber-iosched.c`
- Purpose: implements the Kyber blk-mq I/O scheduler, which throttles per-domain queue depth to hit latency targets.
- Important symbols: domain enums (`KYBER_READ/WRITE/DISCARD/OTHER`), `struct kyber_queue_data`, `struct kyber_hctx_data`, `kyber_timer_fn()`, `kyber_dispatch_request()`, `kyber_completed_request()`, `kyber_limit_depth()`.
- Configuration/observability: sysfs latency target attributes `read_lat_nsec` and `write_lat_nsec`; extensive debugfs exposure under `CONFIG_BLK_DEBUG_FS`; tracepoints from `trace/events/kyber.h`.
- Dependencies: blk-mq scheduler hooks, `sbitmap_queue` token pools, per-CPU latency histograms, timers, request merge helpers, hardware-queue context mapping.
- Integration role: attaches as elevator `"kyber"` and manages dispatch fairness/batching by request domain while feeding back total and device I/O latency percentiles.
- Risks/study notes: dispatch depends on token acquisition and wait-queue wakeups; request lists exist both per-context and per-hctx; only read/write/discard domains contribute latency feedback; batching and domain switching logic is easy to misread without tracing.

## `sources/bpf-next/block/mq-deadline.c`
- Purpose: implements the blk-mq deadline scheduler, adapting classic deadline ideas to multiqueue requests with priority classes.
- Important symbols: `struct deadline_data`, `struct dd_per_prio`, `dd_dispatch_request()`, `dd_insert_requests()`, merge callbacks, `dd_limit_depth()`, sysfs tunables such as `read_expire`, `write_expire`, `writes_starved`, `fifo_batch`, `prio_aging_expire`.
- Scheduling model: maintains per-priority/per-direction RB trees and FIFO lists; dispatch prefers latency-bounded reads but ages lower-priority work to avoid starvation.
- Dependencies: blk-mq scheduler API, request merge helpers, ioprio class mapping (`ioprio_class_to_prio`), debugfs request walkers, queue-wide single-queue scheduling flag.
- Integration role: elevator `"mq-deadline"` / alias `"deadline"` for blk-mq devices, with queue-wide ordering state shared across hardware queues.
- Risks/study notes: `dispatch` list bypasses normal sort/fifo path; bookkeeping counters distinguish queued vs owned-by-driver; correctness depends on lock coverage around list/RB/hash updates; priority aging can dispatch lower-class work ahead of still-pending RT/BE flows.

## `sources/bpf-next/block/opal_proto.h`
- Purpose: defines on-wire constants, enums, bit masks, and packed structs for TCG Opal / self-encrypting drive protocol handling.
- Important symbols: token enums (`enum opal_response_token`, `enum opal_token`), UID/method enums (`enum opal_uid`, `enum opal_method`), feature codes (`FC_*`), packet/header structs (`opal_compacket`, `opal_packet`, `opal_data_subpacket`, `opal_header`), discovery feature descriptors (`d0_*`).
- ABI/binary relevance: all protocol structs are layout-sensitive and use big-endian integer types; discovery and packet parsing code elsewhere will rely on exact field widths and packing.
- Dependencies: only `<linux/types.h>` here, but intended consumers are block security/Opal transport code.
- Integration role: shared protocol description layer for discovery, session management, locking-range operations, and feature parsing.
- Risks/study notes: many constants come directly from TCG specs and must remain stable; variable-length payloads like `struct d0_features` require careful bounds checking by callers; mixed bitfield/byte-array encodings reflect spec layout, not C convenience.

## `sources/bpf-next/block/partitions/Kconfig`
- Purpose: Kconfig menu for enabling partition-table parsers under `CONFIG_BLOCK`.
- Important symbols/config: master toggle `PARTITION_ADVANCED`; per-format booleans such as `MSDOS_PARTITION`, `EFI_PARTITION`, `LDM_PARTITION`, `CMDLINE_PARTITION`, `OF_PARTITION`, plus many architecture-specific legacy formats.
- Dependencies: several entries depend on architecture or other parsers, e.g. BSD/Solaris/UnixWare depend on `MSDOS_PARTITION`; `OF_PARTITION` depends on `OF`; `EFI_PARTITION` selects `CRC32`.
- Integration role: controls which parser objects are compiled and therefore which entries appear in the probing order in `partitions/core.c`.
- Risks/study notes: help text documents intended interoperability and historical limitations; defaults vary by architecture, so parser availability differs across builds.

## `sources/bpf-next/block/partitions/Makefile`
- Purpose: build map for partition parser objects.
- Important symbols: always builds `core.o` when `CONFIG_BLOCK=y`; each parser object is gated by its corresponding config symbol.
- Dependencies: directly mirrors the Kconfig options for partition formats.
- Integration role: compiled object set determines which parser entry points can be referenced from `check_part[]` in `core.c`.
- Risks/study notes: build order does not define probe order; that ordering is hard-coded in `core.c`.

## `sources/bpf-next/block/partitions/acorn.c`
- Purpose: implements several Acorn-family partition parsers: ADFS, Cumana, ICS, PowerTec, EESOX, and optional RISCiX/Linux subformats.
- Important symbols: `adfs_partition()`, `riscix_partition()`, `linux_partition()`, `adfspart_check_*()` functions, local on-disk structs (`riscix_record`, `linux_part`, `ics_part`, `ptec_part`, `eesox_part`).
- Configuration: large parts are conditionally compiled under `CONFIG_ACORN_PARTITION_*`; parser availability and sub-parser behavior change materially with config.
- Dependencies: ADFS boot-block helpers from `<linux/adfs_fs.h>`, generic parser helpers from `check.h`, sector reads via `read_part_sector()`.
- Integration role: supplies multiple probe callbacks used early in `check_part[]`, before MSDOS, because some formats may coexist with stale BIOS partition data.
- Risks/study notes: many formats are heuristic and legacy; sector numbers and cylinder math vary by vendor; several routines depend on boot-sector “magic” or checksum conventions rather than a strong global signature.

## `sources/bpf-next/block/partitions/aix.c`
- Purpose: parses AIX LVM metadata to expose contiguous logical volumes as partitions.
- Important symbols: on-disk structs `lvm_rec`, `vgda`, `lvd`, `lvname`, `ppe`, `pvd`; helpers `read_lba()`, `alloc_pvd()`, `alloc_lvn()`, main entry `aix_partition()`.
- Dependencies: raw sector reads through `read_part_sector()`, kernel allocation helpers, endian conversion, `put_partition()`/`seq_buf` reporting.
- Integration role: unlike simple partition-table parsers, this interprets higher-level LVM metadata and only emits contiguous LVs as block partitions.
- Risks/study notes: only version-1 AIX LVM header is recognized; non-contiguous logical volumes are warned about and not represented as normal partitions; parser assumes enough metadata fits into kmalloc’d structures.

## `sources/bpf-next/block/partitions/amiga.c`
- Purpose: parses Amiga Rigid Disk Block (RDB) partition tables.
- Important symbols: `checksum_block()`, `amiga_partition()`, imported AFFS structures `RigidDiskBlock` and `PartitionBlock`; magic environment indices `NR_HD`, `NR_SECT`, `LO_CYL`, `HI_CYL`.
- Dependencies: AFFS hardblock definitions, overflow helpers, generic partition read/add helpers.
- Integration role: reads RDB from early sectors, validates checksums, walks linked partition blocks, and creates Linux partitions with extra filesystem-type diagnostics in the probe log.
- Risks/study notes: arithmetic is heavily guarded because RDB fields can imply huge geometries; parser tolerates one historical corruption pattern at offset `0xdc`; only up to 16 partitions are walked in this implementation.

## `sources/bpf-next/block/partitions/atari.c`
- Purpose: parses Atari AHDI and optional ICD/Supra partition formats, including linked extended partitions.
- Important symbols: `VALID_PARTITION`, `OK_id()`, `atari_partition()`, use of `struct rootsector` and `struct partition_info` from `atari.h`.
- Dependencies: requires 512-byte logical block size; uses `read_part_sector()`, `put_partition()`, and `seq_buf`.
- Integration role: identifies Atari partitioning heuristically from primary entries, then emits primary, extended, and possibly ICD extra partitions.
- Risks/study notes: no strong magic exists, so validity is inferred from entry plausibility; extended partition walking trusts linked `XGM` records; ICD parsing is compiled in via local `#define ICD_PARTS`, not Kconfig.

## `sources/bpf-next/block/partitions/atari.h`
- Purpose: defines packed on-disk Atari rootsector and partition entry layouts used by the Atari parser.
- Important symbols: `struct partition_info`, `struct rootsector`.
- ABI/binary relevance: field order and packing are essential because parser code casts raw sector data directly to these structs.
- Dependencies: basic compiler/type headers only.
- Study notes: `rootsector` reserves boot-code space and includes both four primary entries and eight ICD extension entries, matching the parser logic in `atari.c`.

## `sources/bpf-next/block/partitions/check.h`
- Purpose: shared parser interface and state for all partition-table detectors.
- Important symbols: `struct parsed_partitions`, `Sector`, `read_part_sector()`, `put_dev_sector()`, `put_partition()`, forward declarations for every parser entry point.
- Dependencies: page cache, block layer types, `seq_buf`, and internal `blk.h` for partition flags/meta types.
- Integration role: this is the contract between `core.c` and each format-specific parser; parsers fill `state->parts[]` and append human-readable probe output into `pp_buf`.
- Risks/study notes: `put_partition()` only records entries when `n < limit`; metadata lives in `parts[n]` and must be set by parsers explicitly.

## `sources/bpf-next/block/partitions/cmdline.c`
- Purpose: implements `blkdevparts=` command-line partition parsing for fixed-layout block devices.
- Important symbols: `struct cmdline_subpart`, `struct cmdline_parts`, parsing helpers, `cmdline_partition()`, `cmdline_parts_verifier()`, `__setup("blkdevparts=", ...)`.
- Configuration/behavior: enabled by `CONFIG_CMDLINE_PARTITION`; supports size, optional `@offset`, name `(name)`, and `ro`/`lk` suffixes; uses `PAGE_SIZE` as a minimum partition-size sanity threshold.
- Dependencies: kernel command-line setup hooks, `memparse`, generic partition helpers, partition metadata (`volname`, readonly flags).
- Integration role: parser runs early in the probe list and can override on-disk partitioning for matching disk names.
- Risks/study notes: parsed definitions are global and reused across devices by name match; overlap detection is only advisory via warnings; power-up lock flag is parsed but not applied into `state->parts[]` in this file.

## `sources/bpf-next/block/partitions/core.c`
- Purpose: central partition scanning, parser dispatch, partition device creation/removal, and partition sysfs/uevent plumbing.
- Important symbols: `check_part[]`, `check_partition()`, `blk_add_partitions()`, `bdev_disk_changed()`, `add_partition()`, `drop_partition()`, `bdev_add/del/resize_partition()`, `read_part_sector()`, `part_type`.
- Probe ordering: hard-coded parser precedence matters, especially for overlapping legacy formats and for GPT/LDM before MSDOS.
- Dependencies: xarray-backed `disk->part_tbl`, block device allocation, sysfs device model, md autodetect, page-cache folio reads, queue/capacity helpers.
- Integration role: converts parser results into live `struct block_device` partition children with dev_t allocation, metadata propagation, uevents, and holder directories.
- Risks/study notes: native-capacity unlock retry path can rescan; partitions beyond EOD are clamped or retried depending on driver support; adding partitions on host-managed zoned devices is rejected; partition overlap checks are enforced for runtime add/resize ioctls.

## `sources/bpf-next/block/partitions/efi.c`
- Purpose: parses EFI GPT partition tables, validates headers/entry arrays, and exposes GPT partition metadata.
- Important symbols: `efi_crc32()`, `last_lba()`, `is_pmbr_valid()`, `is_gpt_valid()`, `find_valid_gpt()`, `utf16_le_to_7bit()`, `efi_partition()`.
- Configuration/behavior: `gpt` kernel command-line flag forces alternate-header probing even if PMBR checks fail; parser can consult `fops->alternative_gpt_sector`.
- Dependencies: CRC32, logical block size math, parser helpers, GPT on-disk structs from `efi.h`, EFI GUID helpers/string conversion.
- Integration role: populates partition bounds, RAID autodetect flags, `PARTUUID`, and sanitized `PARTNAME` metadata for GPT entries.
- Risks/study notes: header and entry CRCs, LBA bounds, and entry size are checked strictly; PMBR detection distinguishes protective vs hybrid MBR; UTF-16 names are downgraded naively to printable 7-bit ASCII.

## `sources/bpf-next/block/partitions/efi.h`
- Purpose: declares GPT/PMBR constants and packed on-disk structs for the EFI parser.
- Important symbols: GUID constants for common partition types, `gpt_header`, `gpt_entry`, `gpt_mbr_record`, `legacy_mbr`, `GPT_*` constants.
- ABI/binary relevance: all structs are packed and endian-qualified because the parser reads raw logical blocks directly into them.
- Dependencies: EFI GUID types and generic kernel type headers.
- Study notes: `gpt_entry_attributes` uses C bitfields, so consumers should treat it as parser-local layout rather than a general serialization API; `GPT_HEADER_SIGNATURE` and entry size constants are central to validation in `efi.c`.
