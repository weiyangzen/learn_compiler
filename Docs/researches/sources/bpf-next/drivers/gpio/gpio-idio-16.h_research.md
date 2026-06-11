# Research: sources/bpf-next/drivers/gpio/gpio-idio-16.h

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-idio-16.h`
- Purpose: public configuration header for the IDIO-16 regmap GPIO library.
- Important symbols/configuration: `struct idio_16_regmap_config` bundles parent device, regmap, IRQ descriptors/count, physical IRQ line, and booleans for missing status register or input filters.
- Dependencies/integration: consumed by concrete board drivers that instantiate the shared helper in `gpio-idio-16.c`.
- Risks/study notes: IRQ descriptor array is mandatory in the implementation, so callers must provide a coherent regmap-IRQ layout even if hardware is simple.
