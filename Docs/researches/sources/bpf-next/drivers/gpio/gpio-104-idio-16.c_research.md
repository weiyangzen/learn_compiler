# Research: sources/bpf-next/drivers/gpio/gpio-104-idio-16.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-104-idio-16.c`
- Purpose: ISA driver for ACCES 104-IDIO-16 family, delegating most GPIO semantics to a shared `gpio-idio-16` helper while supplying board-specific regmap layout and IRQ mapping.
- Important symbols/config: regmap tables expose only a handful of ports (`0x0-0x5`) with register `0x2` marked precious; only GPIOs 16-31 are interrupt-capable, expressed by `IDIO_16_REGMAP_IRQ(_id)` placing 16 IRQ descriptors at logical offsets 16..31.
- Dependencies/integration/risk/study notes: probe is thin: reserve/ioport-map, create regmap, populate `struct idio_16_regmap_config`, and call `devm_idio_16_regmap_register`; because the visible file offloads behavior to `gpio-idio-16.h`, deeper semantics like line naming and IRQ status handling live outside this subset.
