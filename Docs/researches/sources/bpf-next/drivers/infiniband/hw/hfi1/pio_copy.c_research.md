# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/pio_copy.c

Source group: `group-001983-37dc663a66a9`
Grouped report: `Docs/researches/groups/group-001983-37dc663a66a9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/pio_copy.c`
- Purpose: low-level MMIO copy engine for writing packet data into PIO send buffers, both as a one-shot copy and as segmented start/mid/end copies.
- Important symbols/config: `SOP_DISTANCE` models the hardware split between SOP and non-SOP address space; `pio_copy()` is the monolithic path; `seg_pio_copy_start()`, `seg_pio_copy_mid()`, and `seg_pio_copy_end()` support fragmented writes using `pbuf->carry`, `carry_bytes`, and `qw_written`. Helpers like `merge_write8()` and `carry_write8()` encode the unaligned-byte merge logic.
- Dependencies/integration: depends on `struct pio_buf`/`send_context` definitions from `pio.h`, MMIO `writeq()`, and the allocator contract from `sc_buffer_alloc()` that preemption was disabled and `buffers_allocated` incremented before the copy starts.
- Risks: correctness depends on strict sequencing. The copy helpers must always eventually decrement `buffers_allocated` and call `preempt_enable()`. Source alignment requirements differ by API: `pio_copy()` expects 8-byte alignment; segmented mid-copy compensates for misalignment manually. Wrap and SOP-space transitions are subtle and encoded with pointer arithmetic rather than explicit state objects.
- Study notes: treat `qw_written` as the authoritative write cursor in 8-byte units. The segmented path is effectively a tiny state machine for assembling whole quadwords because the hardware cannot consume partial writes.
