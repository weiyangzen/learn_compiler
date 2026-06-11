# Research: sources/bpf-next/drivers/comedi/drivers/das16m1.c

Source group: `group-001204-03d213c133fd`
Grouped report: `Docs/researches/groups/group-001204-03d213c133fd_research.md`

## `sources/bpf-next/drivers/comedi/drivers/das16m1.c`
- Purpose and integration: dedicated CIO-DAS16/M1 driver with FIFO-based AI, IRQ/poll command support, DI/DO, and a secondary 8255 subdevice.
- Important symbols/configuration: queue RAM (`DAS16M1_Q_ADDR_REG`/`DAS16M1_Q_REG`) stores channel/range sequences; one 8254 provides pacing, another counter infers FIFO fill level in `das16m1_handler()`; `das16m1_ai_munge()` strips the lower 4 channel-ID bits from FIFO samples.
- Risks and study notes: hardware imposes unusual chanlist rules, enforced by `das16m1_ai_check_chanlist()`; overflow detection is best-effort only; attach accepts several IRQ values, but `das16m1_irq_bits()` only maps a subset, so some “valid” IRQs program selector value 0.
