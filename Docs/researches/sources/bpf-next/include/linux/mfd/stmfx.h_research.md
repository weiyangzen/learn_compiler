# Research: sources/bpf-next/include/linux/mfd/stmfx.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/stmfx.h`
Register map and shared state for the STMFX multifunction expander, covering global control, IRQ routing, GPIO blocks, and function enablement. Important pieces are `enum stmfx_irqs`, `enum stmfx_functions`, `struct stmfx`, and the exported function enable/disable helpers used by child drivers. Risk centers on suspend/resume and IRQ state caching: the struct stores backup copies and an `irq_src` cache, so bus-lock correctness matters.
