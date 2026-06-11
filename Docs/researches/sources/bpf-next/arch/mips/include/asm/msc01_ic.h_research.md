# Research: sources/bpf-next/arch/mips/include/asm/msc01_ic.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/msc01_ic.h`
Purpose: register map and bit encodings for the MIPS System Controller interrupt controller.

Important symbols/configuration:
- Offset macros `MSC01_IC_*_OFS` name reset, enable/disable, raw/masked status, level, vector, timer, and setup registers.
- Field macros define shifts/masks/bits for reset, level, shadow RAM, timer config, and per-input setup.
- Absolute address macros derive from `MSC01_IC_REG_BASE`.
- `msc_irqmap_t` describes board IRQ routing with `im_irq`, `im_type`, `im_lvl`; `MSC01_IRQ_LEVEL` / `MSC01_IRQ_EDGE` classify trigger type.
- Declares `init_msc_irqs()` and `ll_msc_irq()`.

Dependencies:
- Requires `MSC01_IC_REG_BASE` from platform code; this file only composes addresses from it.

Integration role:
- Board/SoC interrupt-init code uses this header to program the controller and describe IRQ routing.

Risks:
- Address macros depend on an external base define; a wrong base silently targets the wrong MMIO region.
- Register programming is board-specific because the IRQ map is external.

Study notes:
- Treat this as a hardware register spec in C-preprocessor form; pair it with the init routine implementation for behavior.
