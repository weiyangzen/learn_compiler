# Research: sources/bpf-next/arch/arm/include/asm/delay.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/delay.h`
Purpose: loop/timer-based microdelay interface. Key symbols are `UDELAY_MULT`, `UDELAY_SHIFT`, `arm_delay_ops`, `udelay()`, `__bad_udelay`, loop-based helpers, and current-timer registration. Depends on `HZ`, page/param headers, and architecture-provided delay backends; this is the arch timing primitive used across drivers and low-level init. Risks/study: `udelay()` hard-fails at compile/link time for large constant delays and assumes bounded `HZ`/delay ranges for its fixed-point math.
