# Research: sources/bpf-next/drivers/parisc/wax.c

Source group: `group-002943-7a6f813ed82c`
Grouped report: `Docs/researches/groups/group-002943-7a6f813ed82c_research.md`

## `sources/bpf-next/drivers/parisc/wax.c`
- Purpose: driver for the WAX GSC ASIC, mainly IRQ-controller-style setup for child devices.
- Important symbols/config:
  `wax_init_chip()` allocates a `gsc_asic`, claims a fixed GSC interrupt, requests the parent IRQ, programs the interrupt address register, and then invokes generic GSC setup/fixups.
  `wax_choose_irq()` maps known child `sversion` values to hardcoded IRQ lines and optional secondary IRQs.
  `wax_init_irq()` masks and clears interrupt state in the ASIC.
- Dependencies:
  GSC infrastructure from `gsc.h`, parisc device framework, interrupt subsystem, low-level GSC MMIO.
- Integration role: board bus/ASIC glue for PA-RISC systems with WAX, enabling downstream serial, i8042, and EISA devices to get Linux IRQ assignments.
- Risks:
  IRQ mapping is table-driven by `sversion` and falls through silently for unknown children;
  fixed top-level interrupt (`WAX_GSC_IRQ`) assumes platform wiring;
  minimal error recovery once partial setup has happened.
- Study notes:
  this file is small and mostly delegates to generic GSC helpers;
  note the special case where EISA may be a sibling, not a child, so `gsc_fixup_irqs()` is run on the parent as well.
