# Research: sources/bpf-next/drivers/soc/microchip/mpfs-irqmux.c

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/microchip/mpfs-irqmux.c`
- Purpose: programs the PolarFire SoC GPIO interrupt mux from DT `interrupt-map` data.
- Important symbols: `MPFS_IRQMUX_CR`, direct/non-direct routing bounds, `mpfs_irqmux_is_direct_mode()`, `mpfs_irqmux_probe()`.
- Dependencies/integration: uses the parent syscon’s `regmap`, parses OF interrupt-map entries with `of_imap_parser`, and writes one mux control register.
- Risks: behavior depends on strict DT conventions: `#interrupt-cells = <1>`, `#address-cells = <0>`, valid parent IRQ ranges, and a fully populated interrupt-map. Hardcoded controller/line layout and special casing of controller 1 GPIOs 18-23 make the driver very binding-specific.
- Study notes: the mux model is asymmetrical: many GPIO controller 2 lines need no write because corresponding controller 0/1 lines encode the shared selection bit.
