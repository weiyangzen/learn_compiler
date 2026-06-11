# Research: sources/bpf-next/io_uring/loop.h

Source group: `group-003894-71392226393d`
Grouped report: `Docs/researches/groups/group-003894-71392226393d_research.md`

## `sources/bpf-next/io_uring/loop.h`
Tiny interface for loop-mode support. It defines `struct iou_loop_params`, stop/continue enums, inline `io_has_loop_ops()`, and the `io_run_loop()` declaration. Dependency surface is just `linux/io_uring_types.h`. Integration role is to expose the optional loop-step hook on `io_ring_ctx` without embedding policy here. Risk is mostly that `io_has_loop_ops()` uses `data_race(ctx->loop_step)`, so readers must understand it is only a cheap presence check, not full synchronization. Study notes: useful mainly to understand the meaning of `cq_wait_idx` and the existence of the loop fast path.
