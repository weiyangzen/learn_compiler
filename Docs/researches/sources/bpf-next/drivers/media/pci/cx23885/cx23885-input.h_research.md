# Research: sources/bpf-next/drivers/media/pci/cx23885/cx23885-input.h

Source group: `group-002160-3a62a137c7c1`
Grouped report: `Docs/researches/groups/group-002160-3a62a137c7c1_research.md`

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-input.h`
- Purpose: header for IR input-facing entrypoints.
- Important symbols/configuration: `cx23885_input_rx_work_handler`, `cx23885_input_init`, `cx23885_input_fini`.
- Dependencies: requires `struct cx23885_dev` and `u32` from includers.
- Integration role: links core/IR worker code with rc-core integration code.
- Risks: minimal; just declarations.
- Study notes: RX work handler is distinct from the lower-level V4L2 notification handler in `cx23885-ir.c`.
