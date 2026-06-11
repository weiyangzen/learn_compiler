# Research: sources/bpf-next/block/bsg.c

Source group: `group-000965-024a9e914a9c`
Grouped report: `Docs/researches/groups/group-000965-024a9e914a9c_research.md`

## `sources/bpf-next/block/bsg.c`
- Implements the `/dev/bsg/*` frontend and SG v4 / io_uring passthrough ABI for BSG devices.
- `struct bsg_device` binds a request queue to a char device, with knobs for queue depth, timeout, reserved buffer size, ioctl passthrough function, and optional io_uring command handler.
- Core operations: `bsg_ioctl()` handles SG/legacy SCSI commands plus BSG-specific queue controls; `bsg_uring_cmd()` validates required io_uring feature bits and delegates to the device-specific handler; `bsg_register_queue()` / `bsg_unregister_queue()` manage device creation and the optional sysfs `bsg` link from the disk queue.
- Dependencies: cdev/class infrastructure, block queue reference pinning (`blk_get_queue()` / `blk_put_queue()`), SG/SCSI UAPI structs, and optionally `bsg-lib.c` which supplies a generic `sg_io_fn`.
- Risks/study notes: the ABI is intentionally compatibility-heavy; `SG_IO` behavior is delegated, not implemented here. `bsg_check_uring_features()` is a notable policy gate because it hard-requires big SQE/CQE support.
