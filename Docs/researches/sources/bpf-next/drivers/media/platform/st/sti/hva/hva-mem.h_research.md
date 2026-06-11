# Research: sources/bpf-next/drivers/media/platform/st/sti/hva/hva-mem.h

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva-mem.h`
- Purpose: HVA DMA-buffer type and allocator declarations.
- Important symbols: `struct hva_buffer`, `hva_mem_alloc()`, `hva_mem_free()`.
- Dependencies: expects `struct hva_ctx` visibility from includers.
- Integration role: small shared API between HVA core/hardware and codec backend code.
- Risks: none in the header itself.
- Study notes: `struct hva_buffer` is the task/resource handle passed all the way down to `hva_hw_execute_task()`.
