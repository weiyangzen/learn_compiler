# Research: sources/bpf-next/drivers/staging/sm750fb/ddk750_chip.h

Source group: `group-003350-9a9c555e0cfb`
Grouped report: `Docs/researches/groups/group-003350-9a9c555e0cfb_research.md`

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_chip.h`
- Purpose: public chip/PLL/MMIO definitions for the SM750 DDK code.
- Important symbols: global `mmio750`, `peek32()/poke32()`, chip and clock enums, `struct pll_value`, `struct initchip_param`, chip/PLL API prototypes.
- Dependencies/integration: every `ddk750_*` C file depends on this header for register access and shared enums/structs.
- Risks/study notes: `peek32/poke32` assume `mmio750` is valid and mapped. The header exposes global-state access rather than per-device context, which simplifies code but limits isolation.
