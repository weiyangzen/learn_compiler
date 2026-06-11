# Research: sources/bpf-next/arch/powerpc/platforms/pseries/io_event_irq.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/io_event_irq.c`
- Purpose: RTAS IO event interrupt fanout. Retrieves IO-event extended error logs on interrupt and dispatches them through an atomic notifier chain.
- Important symbols/config: exported `pseries_ioei_notifier_list`; `ioei_interrupt()` loops `check-exception` until RTAS stops returning events. `ioei_find_event()` validates RTAS log type and locates the IO event section payload.
- Dependencies/integration: uses `/event-sources/ibm,io-events` OF node, RTAS `check-exception`, platform error-log parsers, and `request_event_sources_irqs()` helper from `event_sources.c`.
- Risks/study notes: one IRQ may represent multiple queued events, so handler intentionally drains in a loop. Events are broadcast to handlers until someone claims them via notifier return semantics; ordering is therefore shared global policy rather than per-scope routing.
