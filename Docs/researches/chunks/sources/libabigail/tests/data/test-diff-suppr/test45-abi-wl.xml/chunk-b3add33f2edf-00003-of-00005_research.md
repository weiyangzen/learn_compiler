## `sources/libabigail/tests/data/test-diff-suppr/test45-abi-wl.xml`

This chunk is generated ABI XML data, not executable code. It describes Linux kernel type layouts for libabigail-style ABI comparison: structs/classes, typedefs, enums, anonymous unions, member offsets, sizes, source file paths, and `type-id-*` references.

Important visible symbols include block/device core ABI types: `gendisk`, `disk_part_tbl`, `hd_struct`, `device`, `device_type`, `bus_type`, `device_driver`, `dev_pm_ops`, `dev_pm_info`, `wakeup_source`, `block_device_operations`, `block_device`, `request_queue`, `request`, `queue_limits`, `bio_set`, and `mempool_s`. It also covers related subsystems such as firmware nodes (`fwnode_handle`, `fwnode_operations`), backing device/writeback state (`backing_dev_info`, `bdi_writeback`), block cgroups (`blkcg`, `blkcg_gq`), UAPI structs (`sg_io_v4`, `blk_zone`, `perf_event_attr`), signal ABI (`kernel_siginfo`, `sigval`), memory compaction (`compact_control`), and perf events (`perf_event_context`, `pmu`, `perf_cpu_context`, `perf_event`, `hw_perf_event`).

Dependencies are encoded through `type-id` references rather than includes. Many referenced IDs are defined outside this chunk, so this is only a partial ABI graph. Source locations point into Linux headers such as `include/linux/blkdev.h`, `include/linux/device.h`, `include/linux/pm.h`, `include/uapi/linux/perf_event.h`, and `arch/arm64/include/asm/device.h`, indicating the captured ABI is architecture- and configuration-sensitive.

Integration role: this file is test fixture data for ABI diff/suppression behavior. The precise `size-in-bits`, `layout-offset-in-bits`, anonymous union/class structure, enum values, and typedef aliases are the meaningful content consumed by ABI tooling.

Risks and study notes: do not hand-edit casually; generated layout data is brittle. Bitfields appear as unusual low bit offsets, anonymous unions have empty member names, and incomplete declarations such as `lockdep_map`/`lock_class_key` may be intentional. UAPI structs like `sg_io_v4`, `blk_zone`, and `perf_event_attr` are especially ABI-sensitive because field order, width, and padding are part of the contract.
