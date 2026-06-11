# Research: sources/bpf-next/drivers/irqchip/irq-vic.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-vic.c`
Purpose: ARM PL190/PL192 VIC driver supporting standalone and cascaded controllers, vendor variations, and syscore PM restore. Key symbols are `struct vic_device`, global `vic_devices[]`, registration helpers (`vic_register`, `__vic_init`), top-level/cascaded handlers, PM save/restore of enable/select/soft/protect state, and ST-specific second-block handling. Dependencies are OF or legacy init, ARM exception hooks, AMBA cell-ID probing, and optional PM syscore. Integration role: each VIC gets a simple domain backed by level IRQ handlers; top-level mode installs `vic_handle_irq`, while cascaded mode attaches `vic_handle_irq_cascaded` to a parent IRQ. Risks/study notes: resume-source bookkeeping is per-controller and only valid for configured `resume_sources`; ST-modified 64-IRQ hardware is handled by probing an offset “second block,” which is easy to miss when tracing register accesses.
