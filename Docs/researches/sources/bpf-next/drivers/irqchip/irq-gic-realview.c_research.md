# Research: sources/bpf-next/drivers/irqchip/irq-gic-realview.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-gic-realview.c`
- Purpose: RealView-specific wrapper around standard GIC init that first reprograms a syscon/PLD register so the board exposes the GIC in “NEW mode”.
- Important symbols: `syscon_pldset_of_match[]` selects the correct PLD control register offset for several RealView syscon variants; lock register and interrupt mode bit definitions.
- Core flow: finds a matching syscon node, unlocks the system register block, writes `PLD_INTMODE_NEW_NO_DCC`, relocks, logs success, then falls through to `gic_of_init()`.
- Integration: registered for `"arm,tc11mp-gic"` and `"arm,eb11mp-gic"` compatibles.
- Risks/study notes: init hard-fails if the syscon is unavailable; this file is purely a board quirk layer and does not implement IRQ delivery itself.
