# Research: sources/bpf-next/arch/m68k/sun3/sun3ints.c

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/m68k/sun3/sun3ints.c`
Purpose: Sun-3 interrupt control, timer IRQ handling, and LED heartbeat. Key symbols are `sun3_enable_irq`, `sun3_disable_irq`, `sun3_init_IRQ`, `sun3_int5`, and `sun3_int7`; dependencies include intersil clock clear, `kstat_irqs_cpu`, and `sun3_leds()`. Risk is low, but note the timer handler manually toggles IRQ5 around `legacy_timer_tick()`.
