# Research: sources/bpf-next/drivers/mfd/twl-core.h

Source group: `group-002296-93dc5b7ee173`
Grouped report: `Docs/researches/groups/group-002296-93dc5b7ee173_research.md`

## `sources/bpf-next/drivers/mfd/twl-core.h`
- Purpose: tiny internal header declaring the TWL4030/TWL6030 IRQ init/exit hooks used by `twl-core.c` and IRQ support files.
- Important symbols/config: `twl6030_init_irq()`, `twl6030_exit_irq()`, `twl4030_init_irq()`, `twl4030_exit_irq()`, `twl4030_init_chip_irq()`.
- Dependencies: only the C files in this directory; no standalone logic.
- Integration role: ties the transport/core file to per-family IRQ implementations without exposing those helpers in public UAPI-style headers.
- Risks: none in isolation; correctness depends on matching definitions elsewhere.
- Study notes: this file mainly signals that TWL IRQ support is split by family and compiled as internal helpers.
