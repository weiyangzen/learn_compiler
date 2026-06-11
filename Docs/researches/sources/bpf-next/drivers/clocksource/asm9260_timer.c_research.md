# Research: sources/bpf-next/drivers/clocksource/asm9260_timer.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clocksource/asm9260_timer.c`
- Purpose/integration: Alphascale ASM9260 timer driver using TC0 as a clockevent and TC1 as a clocksource. It relies on the block’s unusual set/clear register aliases.
- Key points/risks/study notes: important symbols are `HW_TCR`, `HW_MCR`, `HW_MR0/HW_MR1`, `event_dev`, and the global `priv`. Study the comment that TC1 needs `MR1 = 0xffffffff` even when match actions are disabled; that is a hardware-specific quirk embedded in the implementation.
