# Research: sources/bpf-next/drivers/bcma/driver_mips.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/bcma/driver_mips.c`
- Purpose: BCMA MIPS74K core support for IRQ routing, boot-device detection, NVRAM source selection, serial early init, and chip-specific interrupt quirks.
- Important symbols/config: `bcma_core_mips_irq()/set_irq()`, `bcma_core_mips_early_init()/init()`, `bcma_cpu_clock()`, boot-device enum and detection helpers, quirk helpers for BCM47162A0 and BCM5357B0.
- Dependencies: BCMA core/chipcommon/PMU helpers, optional BCM47XX NVRAM init, serial register metadata, per-core lookup APIs.
- Integration role: this is the SoC-side policy layer that maps BCMA cores onto CPU interrupt lines and initializes early MIPS-platform services.
- Risks/study notes: IRQ routing is highly chip-specific and uses hardcoded assignments; unknown chips fall back to generic `bcma_core_irq(core, 0)` plus an error log; recursive IRQ reassignment in `bcma_core_mips_set_irq()` can move an existing user to IRQ0 to free a line, which is subtle but intentional.
