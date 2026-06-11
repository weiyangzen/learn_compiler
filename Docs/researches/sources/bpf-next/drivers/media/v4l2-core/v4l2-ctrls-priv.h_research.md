# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-ctrls-priv.h

Source group: `group-002271-8bf902a67c87`
Grouped report: `Docs/researches/groups/group-002271-8bf902a67c87_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-ctrls-priv.h`
- Purpose: private internal header shared across the V4L2 controls implementation files.
- Important symbols: debug macro `dprintk`, driver-op helpers `has_op`/`call_op`, state helpers `is_cur_manual()`, `is_new_manual()`, `user_flags()`, and prototypes for core/API/request cross-file functions.
- Dependencies: expects `struct video_device`, `struct v4l2_ctrl`, `struct v4l2_ctrl_ref`, request/media types, and `pr_fmt()` to be defined by includers.
- Integration role: this header is the glue between `v4l2-ctrls-core.c`, `v4l2-ctrls-api.c`, and `v4l2-ctrls-request.c`; it centralizes cross-module internals that are not exposed in public headers.
- Risks: macro-heavy API means semantic coupling is implicit. `call_op(master, op)` silently returns 0 when an op is absent, so callers depend on optional-op semantics rather than explicit checks.
- Study notes: the header is small but important; read it first to understand common idioms used throughout the controls code, especially manual/auto cluster state and exported internal helpers.
