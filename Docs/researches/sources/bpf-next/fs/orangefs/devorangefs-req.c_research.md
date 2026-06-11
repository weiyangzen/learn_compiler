# Research: sources/bpf-next/fs/orangefs/devorangefs-req.c

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/devorangefs-req.c`
- Purpose: character device `/dev/pvfs2-req` implementing the kernel/userspace request-response transport for OrangeFS operations.
- Important symbols: `orangefs_devreq_read()`, `orangefs_devreq_write_iter()`, `orangefs_devreq_ioctl()`, `orangefs_devreq_open()`, `orangefs_devreq_release()`, `orangefs_dev_init()`, `orangefs_dev_cleanup()`, `orangefs_userspace_version`.
- Dependencies: OrangeFS global request list and in-progress hash table, shared bufmap subsystem, mount/remount tracking, debugfs helpers, ioctl protocol constants from `orangefs-dev-proto.h`, and many op state helpers.
- Integration role: this is the control-plane ABI between kernel module and userspace daemon. Reads hand queued upcalls to userspace; writes match downcalls by tag and wake the waiting kernel op; ioctls negotiate sizes/magic, initialize bufmap, and trigger remount/debug operations.
- Risks: single-opener enforcement via `open_access_count` is strict; protocol version/magic mismatches hard-fail; read/write require exact framing sizes; trailer handling is specialized to `READDIR`; failure paths must requeue or purge ops correctly to avoid stranded waiters.
- Study notes: the `read()` side serializes `version + magic + tag + upcall`, then moves the op from request list to “in progress”; the `write_iter()` side removes the op from the hash table, copies a `downcall`, optionally a trailer, then marks the op serviced.
