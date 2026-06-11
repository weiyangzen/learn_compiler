# Research: sources/bpf-next/arch/arm/mach-mv78xx0/irq.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mv78xx0/irq.c`
- Legacy IRQ setup for MV78xx0. It initializes Orion generic IRQ handling for low/high/error banks, installs a custom `handle_irq` routine that reads cause/mask registers and dispatches the highest pending IRQ, and sets up GPIO IRQs.
- Dependencies: Orion GPIO/IRQ helpers and bridge register offsets. Risks/study notes: the handler short-circuits after the first hit in each bank read, so interrupt latency/order is strictly register-bit driven.
