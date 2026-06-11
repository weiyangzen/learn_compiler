# Research: sources/bpf-next/drivers/block/loop.c

Source group: `group-001065-9827a72a878e`
Grouped report: `Docs/researches/groups/group-001065-9827a72a878e_research.md`

## `sources/bpf-next/drivers/block/loop.c`

Purpose: loop block driver binding a block device to a regular file or block-device backing store. It supports dynamic device creation/removal, configurable offset/size/block size/direct I/O, partition scanning, and request forwarding through async file I/O or fallocate/fsync-backed operations.

Important symbols/configuration:
- Device state: `enum { Lo_unbound, Lo_bound, Lo_rundown, Lo_deleting }` and `struct loop_device`.
- Request context: `struct loop_cmd` plus per-cgroup worker model `struct loop_worker`.
- Binding/configuration: `loop_configure()`, `loop_change_fd()`, `loop_clr_fd()`, `__loop_clr_fd()`, `loop_set_status()`, `loop_set_block_size()`, `loop_set_dio()`.
- Validation/helpers: `loop_validate_file()`, `loop_assign_backing_file()`, `loop_check_backing_file()`, `lo_calculate_size()`, `loop_update_limits()`, `loop_update_dio()`.
- I/O path: `loop_queue_rq()`, `loop_queue_work()`, `loop_process_work()`, `loop_handle_cmd()`, `do_req_filebacked()`, `lo_rw_aio()`, `lo_complete_rq()`.
- Control plane: `/dev/loop-control` via `loop_control_ioctl()`, block-device ioctls via `lo_ioctl()` and `lo_compat_ioctl()`.
- Global tunables: `max_loop`, `max_part`, `hw_queue_depth`, derived `part_shift`.

Dependencies:
- Uses blk-mq, gendisk, miscdevice, idr, sysfs, cgroup/memcg APIs, fallocate/fsync/read_iter/write_iter, and VFS stat/query helpers.
- ABI depends on `uapi/linux/loop.h` (`loop_info`, `loop_info64`, `loop_config`, ioctl numbers/flags).
- Optional code paths depend on `CONFIG_COMPAT`, `CONFIG_BLK_CGROUP`, `CONFIG_MEMCG`, and `CONFIG_BLOCK_LEGACY_AUTOLOAD`.

Integration role:
- Registers block major `LOOP_MAJOR` and misc device `loop-control`.
- Supports on-demand device instantiation (`loop_probe`) and explicit lifecycle management (`LOOP_CTL_ADD/REMOVE/GET_FREE`).
- Exposes sysfs attributes under a `loop/` group: backing file, offset, sizelimit, autoclear, partscan, dio.
- Presents standard block ops through `lo_fops`; per-device blk-mq queue depth comes from module parameter `hw_queue_depth`.

Risks:
- Concurrency is central: configuration, FD switching, and teardown rely on `loop_validate_mutex`, `lo_mutex`, queue freezing, and memory barriers; mistakes here can create recursion or use-after-free on backing files.
- `loop_validate_file()` prevents loop-on-itself recursion by traversing bound loop devices; this depends on correct locking and `lo_state` ordering.
- The request path may complete synchronously or asynchronously; comments warn not to touch `cmd` after `do_req_filebacked()` without care.
- `loop_clear_limits()` updates queue limits without freezing from inside request context and explicitly documents this as dangerous/temporary.
- Behavior varies by backing file capabilities: direct I/O, discard/zeroes, and accurate size reporting can silently degrade.

Study notes:
- Separate the code into three planes: device lifecycle/control (`loop_add/remove`, ioctls), request forwarding, and worker/cgroup scheduling.
- `loop_update_limits()` plus `loop_update_dio()` determine the exported block semantics after bind/reconfigure.
- `Lo_rundown`/`LO_FLAGS_AUTOCLEAR` are the key teardown states to follow through `lo_release()` and `__loop_clr_fd()`.
- The cgroup-aware worker tree is an important modern addition; root cgroup requests use `rootcg_work`, others get per-css workers with idle reclamation.
