# Research: sources/bpf-next/drivers/misc/ocxl/afu_irq.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/ocxl/afu_irq.c`
- Purpose: AFU interrupt allocation/mapping layer for OCXL contexts.
- Important symbols: private `struct afu_irq`, ID/offset translation helpers, exported `ocxl_afu_irq_alloc()`, `ocxl_afu_irq_free()`, `ocxl_afu_irq_get_addr()`, and `ocxl_irq_set_handler()`.
- Dependencies: IRQ domain/XIVE APIs, POWER OCXL platform helpers (`pnv-ocxl.h`, `xive.h`), `ocxl_internal.h`, tracing.
- Integration role: per-context interrupt IDs are allocated from an `idr`, backed by platform link IRQs, mapped to Linux virqs, exposed to userspace as mmap offsets, and optionally bound to eventfd-backed handlers by `file.c`.
- Risks: `ocxl_afu_irq_free_all()` iterates `idr_for_each_entry()` while freeing entries but does not remove them from the IDR here, so safety depends on `afu_irq_free()` side effects not invalidating iteration unexpectedly; IRQ mmap offsets are page-granular and must match `context.c` logic exactly.
- Study notes: the hardware trigger address comes from XIVE chip data `xd->trig_page`, which is what userspace maps for AFU interrupt signaling.
