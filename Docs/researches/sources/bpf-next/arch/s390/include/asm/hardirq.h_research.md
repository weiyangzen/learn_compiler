# Research: sources/bpf-next/arch/s390/include/asm/hardirq.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/hardirq.h`
Minimal hardirq arch hooks backed by lowcore. `local_softirq_pending()`, `set_softirq_pending()`, and `or_softirq_pending()` operate on `get_lowcore()->softirq_pending`; `ack_bad_irq()` logs unexpected vectors. Integration is with generic hardirq accounting and lowcore per-CPU storage; risk is that these helpers assume lowcore access is always valid and cheap.
