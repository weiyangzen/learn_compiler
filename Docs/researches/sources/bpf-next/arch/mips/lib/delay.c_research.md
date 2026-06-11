# Research: sources/bpf-next/arch/mips/lib/delay.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lib/delay.c`
Purpose: generic MIPS busy-wait delay primitives when platform-specific delay is absent.

Important symbols/configuration: `__delay`, `__udelay`, `__ndelay`; `__delay` is a tight decrement loop in asm; micro/nano delay convert time units using `raw_current_cpu_data.udelay_val`, `HZ`, and fixed multipliers.

Dependencies/integration: compiled only when `!CONFIG_HAVE_PLAT_DELAY`; provides kernel standard delay symbols.

Risks: timing quality depends on calibrated `udelay_val`; only appropriate for short delays.

Study notes: the comments explain the multiplier-based division avoidance.
