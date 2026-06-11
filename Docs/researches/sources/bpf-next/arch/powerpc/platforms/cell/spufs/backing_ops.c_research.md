# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/backing_ops.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/backing_ops.c`
- Purpose: emulated register/channel operations against a saved `spu_state` instead of live hardware.
- Important symbols: mailbox/signal/runcntl helpers such as `spu_backing_mbox_read()`, `spu_backing_wbox_write()`, `spu_backing_runcntl_write()`, `spu_backing_set_mfc_query()`, and exported ops table `spu_backing_ops`.
- Dependencies/config: operates entirely on `ctx->csa` and `struct spu_context`; mirrors the `spu_context_ops` interface from `spufs.h`.
- Integration role: used whenever a context is not currently bound to hardware, allowing many `spufs` files to expose state uniformly in saved and runnable modes.
- Risks: some operations are stubbed or partial, notably `spu_backing_send_mfc_command()` always returns `-EAGAIN`; event/channel counters are manually simulated and can diverge from hardware semantics if used incorrectly.
- Study notes: compare side-by-side with `hw_ops.c`; the symmetry is deliberate and reveals which file operations are supposed to work in both saved and active states.
