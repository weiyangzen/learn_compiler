# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/hw_ops.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/hw_ops.c`
- Purpose: live-hardware implementation of `spu_context_ops` against MMIO registers of an active SPU.
- Important symbols: hardware mailbox/signal/runcntl/MFC helpers such as `spu_hw_mbox_read()`, `spu_hw_wbox_write()`, `spu_hw_send_mfc_command()`, `spu_hw_restart_dma()`, and exported `spu_hw_ops`.
- Dependencies/config: uses `in_be32/out_be32/out_be64`, interrupt mask/stat helpers, `ctx->spu->problem` and `ctx->spu->priv2`.
- Integration role: selected when a context is bound to a physical SPU by the scheduler; file operations call through this table transparently.
- Risks: many helpers require `register_lock` and exact hardware ordering; `spu_hw_send_mfc_command()` infers result from a reread of the class/cmd register and only distinguishes a few status codes; busy-wait stop in `spu_hw_runcntl_stop()`.
- Study notes: compare carefully with `backing_ops.c` to see which behaviors are true hardware access versus saved-state emulation.
