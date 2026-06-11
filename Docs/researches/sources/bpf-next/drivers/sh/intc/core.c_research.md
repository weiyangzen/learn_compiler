# Research: sources/bpf-next/drivers/sh/intc/core.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/intc/core.c`
- Purpose: subsystem core for registering interrupt controllers, mapping vectors to Linux IRQs, constructing per-controller state, and restoring controller state across suspend/resume.
- Key symbols/config: global `intc_list`, `intc_big_lock`, `default_prio_level`; `register_intc_controller()`, `intc_register_irq()`, `intc_suspend()/resume()`, `intc_subsys`, and device/syscore registration.
- Dependencies/integration: consumes platform-provided `struct intc_desc` / `struct intc_hw_desc`, builds IRQ domains, installs `irq_chip`s, populates radix-tree translation tables, and cooperates with subgroup/VIRQ code.
- Risks: heavy init-time complexity and many manual allocations/mappings; several arrays are sized from descriptor metadata and must match handle encoding assumptions; error unwinding is nontrivial.
- Study notes: this is the central file to understand controller bring-up. Read it with [`handle.c`](sources/bpf-next/drivers/sh/intc/handle.c) and [`virq.c`](sources/bpf-next/drivers/sh/intc/virq.c).
