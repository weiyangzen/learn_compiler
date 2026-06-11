# Research: sources/bpf-next/drivers/target/target_core_user.c

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/target/target_core_user.c`
- Purpose: implements the `user` target backend (`tcmu`) for LIO/TCM, exposing a UIO shared-memory mailbox + command ring + data area so userspace can execute SCSI commands on behalf of the kernel target.
- Important symbols/config: `struct tcmu_dev` is the core per-device state; `struct tcmu_cmd` tracks in-flight/request-buffer state; `struct tcmu_tmr` carries task-management notifications; module params `global_max_data_area_mb`, `block_netlink`, `reset_netlink` control global page pressure and netlink recovery; configfs/device attrs expose `cmd_time_out`, `qfull_time_out`, `dev_config`, `dev_size`, `nl_reply_supported`, `free_kept_buf`, `reset_ring`, etc.
- Dependencies: tightly bound to target core (`se_device`, `se_cmd`, backend ops), UIO (`uio_register_device`, mmap fault handling), generic netlink (`TCM-USER` family for add/remove/reconfig/device-done notifications), xarray for page and command indexing, timers/workqueues for timeout and reclaim processing.
- Integration role: bridges kernel SCSI target requests into userspace by allocating data blocks, building `tcmu_cmd_entry` ring records, notifying userspace via UIO, handling completions back from shared memory, and reconfiguring device metadata via netlink/configfs.
- Risks: the file explicitly assumes malicious userspace and avoids trusting shared-memory offsets/sizes; correctness depends on strict lock ordering (`root_udev_mutex` before `cmdr_lock`), ring head/tail consistency, xarray command lifetime, and timeout/reset cleanup. KEEP_BUF, reclaim, and mmap page-fault races are carefully handled but are subtle failure surfaces.
- Study notes: follow the hot path `tcmu_queue_cmd()` -> `queue_cmd_ring()` -> userspace completion via `tcmu_irqcontrol()`/`tcmu_handle_completions()`. For memory-pressure behavior, read `find_free_blocks()` and `tcmu_blocks_release()`. For admin/recovery flows, inspect netlink helpers plus `tcmu_block_dev()` and `tcmu_reset_ring()`.
