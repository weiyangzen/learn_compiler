# Research: sources/bpf-next/fs/fuse/dev_uring_i.h

Source group: `group-003585-c4b01aee67b0`
Grouped report: `Docs/researches/groups/group-003585-c4b01aee67b0_research.md`

## `sources/bpf-next/fs/fuse/dev_uring_i.h`
- **Purpose:** Internal declarations and lightweight helpers for the io-uring transport.
- **Important symbols:** `enum fuse_ring_req_state` defines entry state transitions; `struct fuse_ring_ent`, `struct fuse_ring_queue`, and `struct fuse_ring` define the in-kernel ring topology; inline helpers expose `fuse_uring_abort`, `fuse_uring_wait_stopped_queues`, and `fuse_uring_ready`.
- **Dependencies/config:** Under `CONFIG_FUSE_IO_URING` it includes full type/function declarations; otherwise it compiles to no-op stubs so the rest of FUSE can call these helpers unconditionally.
- **Integration role:** Shared contract between `dev.c`, `dev_uring.c`, and broader FUSE connection code.
- **Risks:** The header embeds important behavior in inline teardown/readiness helpers; incorrect assumptions about stubbed-out behavior in non-io-uring builds would cause feature skew.
- **Study notes:** This file is the compact map of the io-uring subsystem’s data model. Read it before `dev_uring.c` to understand queue/entry ownership and stop semantics.
