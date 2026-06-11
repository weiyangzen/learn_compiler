# Research: sources/bpf-next/drivers/media/pci/cobalt/cobalt-irq.h

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-irq.h`
- Purpose: IRQ API declarations.
- Important symbols: `cobalt_irq_handler()`, `cobalt_irq_work_handler()`, `cobalt_irq_log_status()`.
- Integration role: shared between driver core and V4L2 logging.
- Study notes: work handler separation reflects subdev interrupt handling outside hard IRQ context.
