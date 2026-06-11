# Research: sources/bpf-next/include/linux/bsg.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/bsg.h`
Purpose: higher-level BSG registration API for exposing SG_IO and io_uring command handling on a request queue. Important symbols are `bsg_sg_io_fn`, `bsg_uring_cmd_fn`, and queue registration/unregistration functions. It depends on UAPI `linux/bsg.h` plus request-queue/device/io_uring forward declarations; integration is at the queue/device boundary rather than per-job internals. Risk/study note: drivers can independently implement classic SG_IO and uring paths, so feature parity and timeout/open-for-write handling need attention.
