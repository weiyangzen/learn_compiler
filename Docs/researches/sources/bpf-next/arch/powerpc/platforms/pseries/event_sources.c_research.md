# Research: sources/bpf-next/arch/powerpc/platforms/pseries/event_sources.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/event_sources.c`
- Purpose: tiny helper to request up to 16 interrupts from an OF `event-sources` node.
- Important symbols/config: `request_event_sources_irqs()` loops `of_irq_get(np, i)` and `request_irq()` until no more IRQs are found.
- Dependencies/integration: used by event-source clients such as `io_event_irq.c`.
- Risks/study notes: returns early on the first missing IRQ or request failure, so partially registered prefixes are possible and cleanup is delegated to callers/platform lifecycle.
