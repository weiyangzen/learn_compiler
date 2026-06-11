# Research: sources/bpf-next/io_uring/loop.c

Source group: `group-003894-71392226393d`
Grouped report: `Docs/researches/groups/group-003894-71392226393d_research.md`

## `sources/bpf-next/io_uring/loop.c`
Implements the “loop ops” execution mode driven by `ctx->loop_step`, including wait/schedule behavior around CQE targets and local task work. Important functions are `io_loop_wait`, `__io_run_loop`, and exported `io_run_loop`; the key contract is `ctx->loop_step(ctx, &lp)` returning `IOU_LOOP_CONTINUE` or `IOU_LOOP_STOP`. It depends on core locking/work helpers from `io_uring.h`, wait helpers, and CQ overflow flushing. Integration role is a specialized alternate execution path reached from `io_uring_enter()` when `io_has_loop_ops(ctx)` is true. Risks are around correctness of `cq_wait_idx` interpretation, signal interruption, and reliance on `ctx->loop_step` being stable and well-behaved under `uring_lock`. Study notes: this is small but nontrivial; read alongside `loop.h` and the `io_uring_enter()` branch that invokes it.
