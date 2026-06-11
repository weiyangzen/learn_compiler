# Research: sources/bpf-next/arch/m68k/sun3x/config.c

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/m68k/sun3x/config.c`
Purpose: Sun-3x machine setup and machine-hook installation. It calls `sun3x_prom_init()`, wires scheduler/IRQ/reset/hwclk/model/hardware-list callbacks, and points `sun3_intreg` at the Sun-3x interrupt register; `sun3_leds()` is a no-op stub here. Study note: this file is intentionally thin, with most firmware/time behavior delegated elsewhere.
