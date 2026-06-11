# Research: sources/bpf-next/io_uring/tctx.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/tctx.c`
- Purpose: per-task io_uring context management, io-wq creation, ctx<->task membership tracking, registered ring-fd handling, and forked restriction cloning.
- Important symbols: `io_uring_alloc_task_context()`, `__io_uring_add_tctx_node*()`, `io_uring_del_tctx_node()`, `io_uring_clean_tctx()`, ring-fd register/unregister helpers, `__io_uring_fork()`.
- Dependencies/integration: interacts with `io_wq`, ring restrictions/BPF filters, SQPOLL setup, and register opcodes that use registered ring fds.
- Risks/study notes: xarray `tctx->xa` is the authoritative mapping from ctx to task-node; add/remove ordering with `ctx->tctx_lock` matters for cancellation and worker-limit propagation; ring-fd registration validates that targets are themselves io_uring fds.
