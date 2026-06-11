# Research: sources/bpf-next/drivers/media/platform/st/sti/hva/hva-hw.c

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva-hw.c`
- Purpose: HVA hardware management: probe, PM, IRQ handling, register setup, and task execution.
- Important symbols: HVA register offsets, IRQ top/thread handlers for status and error channels, `hva_hw_probe()`, `hva_hw_execute_task()`, runtime PM hooks, and optional register dump.
- Dependencies: platform resources, clocks, runtime PM, IRQ framework, `hva.h`/`hva-hw.h`.
- Integration role: owns direct interaction with the encoder IP. Codec backends prepare a DMA task buffer; this file pushes the command FIFO, waits for completion, and maps interrupt status back to a `hva_ctx`.
- Risks: single `completion` and `protect_mutex` serialize the entire device, so one stuck task blocks all instances; context lookup relies on 8-bit client IDs embedded in hardware status; PM/error paths manipulate interrupts and clocks in tight sequence.
- Study notes: task submission writes two FIFO words: command+client ID, then task descriptor physical address. That is the essential software/hardware boundary.
