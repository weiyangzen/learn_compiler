# Research: sources/bpf-next/include/soc/sa1100/pwer.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/sa1100/pwer.h`
- Purpose: wake-source configuration API for SA1100-family GPIO and system-controller interrupts.
- Important symbols: `sa11x0_gpio_set_wake()` and `sa11x0_sc_set_wake()`.
- Dependencies: none.
- Integration role: platform IRQ/power code uses these hooks to mark wake-capable sources.
- Risks: simple ABI with no context about locking or valid IRQ/GPIO ranges.
- Study notes: extremely small header; value is in the implementation and callers.
