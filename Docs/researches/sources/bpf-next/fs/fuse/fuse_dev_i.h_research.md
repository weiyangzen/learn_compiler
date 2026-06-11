# Research: sources/bpf-next/fs/fuse/fuse_dev_i.h

Source group: `group-003586-3d68c729cfc2`
Grouped report: `Docs/researches/groups/group-003586-3d68c729cfc2_research.md`

## `sources/bpf-next/fs/fuse/fuse_dev_i.h`
- Purpose: internal header for `/dev/fuse` device-side request transport and data-copying helpers.
- Important symbols/config:
  - Request ID layout: ordinary requests are even, interrupts are odd via `FUSE_INT_REQ_BIT` and `FUSE_REQ_ID_STEP`.
  - `struct fuse_copy_state` tracks userspace/kernel/pipe/io_uring copy progress for request args.
  - `FUSE_DEV_FC_DISCONNECTED` is a sentinel stored in `fud->fc` after device close.
  - `fuse_dev_fc_get()` uses `smp_load_acquire()` to read the connection pointer safely.
- Dependencies:
  - Forward-declares `fuse_req`, `fuse_args`, `fuse_pqueue`, `fuse_iqueue`, `fuse_forget_link`; concrete layouts live in `fuse_i.h`.
  - Public to other FUSE implementation files such as `inode.c`, which includes it for device/connection integration.
- Integration role:
  - Exposes helpers for request lookup (`fuse_req_hash()`, `fuse_request_find()`), request teardown (`fuse_dev_end_requests()`), data marshaling (`fuse_copy_*()`), and queueing forget/interrupt messages onto the input queue.
  - `__fuse_get_dev()` is the low-level guard used before dereferencing a device’s connection.
- Risks:
  - The `fud->fc` lifetime rules are delicate: comments explicitly call out exceptions where the returned pointer is not safe to dereference.
  - Copy state spans pipes, folios/pages, iterators, and io_uring-specific bookkeeping; transport bugs here would corrupt protocol framing or userspace-visible data.
- Study notes:
  - This file is mostly contract and concurrency documentation; the memory-ordering comment around `fuse_dev_fc_get()` matters more than the amount of code.
