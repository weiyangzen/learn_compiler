# Research: sources/bpf-next/drivers/clocksource/em_sti.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clocksource/em_sti.c`
- Purpose/integration: Renesas Emma Mobile STI timer driver implemented as a platform driver that shares one hardware block between a 48-bit clocksource and a oneshot clockevent.
- Key points/risks/study notes: `struct em_sti_priv`, `em_sti_start()/stop()` refcount hardware usage between clocksource and clockevent, and `em_sti_set_next()` programs compare A under a raw spinlock. This file is a good study case for shared-hardware arbitration between the two generic timing frameworks.
