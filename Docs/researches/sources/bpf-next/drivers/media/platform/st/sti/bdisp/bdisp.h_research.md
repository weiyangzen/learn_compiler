# Research: sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp.h

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp.h`
- Purpose: shared internal types for the BDISP driver.
- Important symbols: `MAX_NB_NODE`, `struct bdisp_fmt`, `struct bdisp_frame`, `struct bdisp_ctx`, `struct bdisp_dev`, and debug snapshot types `bdisp_request`/`bdisp_dbg`.
- Dependencies: includes V4L2/VB2 types, clock/platform headers, and expects `struct bdisp_node` from `bdisp-reg.h` to be visible to consumers.
- Integration role: central schema connecting V4L2 state, hardware node memory, device-level synchronization, and debug/perf bookkeeping across `bdisp-v4l2.c` and `bdisp-hw.c`.
- Risks: node count is compile-time limited to `2 * 2`; `paddr[4]` allows more planes than currently used, but queue code only supports single-contig allocation.
- Study notes: `bdisp_ctx` is lightweight and per-filehandle; hardware-global data such as clock, regs, IRQ queue, and debugfs live in `bdisp_dev`.
