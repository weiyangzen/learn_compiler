# Research: sources/bpf-next/drivers/xen/events/Makefile

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/xen/events/Makefile`
- Purpose: builds the Xen event-channel subsystem composite object.
- Important symbols/config: `events-y += events_base.o events_2l.o events_fifo.o`.
- Dependencies/integration: selected from parent `drivers/xen/Makefile`; indicates both 2-level and FIFO ABI implementations are always built into the events composite.
- Risks: runtime selection, not build-time exclusion, determines which ABI implementation is active.
- Study notes: useful index before reading `events_2l.c`.
