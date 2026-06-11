# Research: sources/bpf-next/drivers/gpio/gpio-max7360.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-max7360.c`
- Purpose: regmap/gpio-regmap driver for MAX7360 GPIO and GPO-capable keypad-column functions, with optional per-port IRQ integration.
- Important symbols/configuration: two logical variants are selected via OF match data: port GPIOs vs keypad-column GPOs; `max7360_set_gpos_count()` repurposes some keypad columns as GPIO outputs through the `MAX7360_REG_DEBOUNCE` `MAX7360_PORTS` field; GPIO outputs are written through PWM duty-cycle registers, requiring custom `reg_mask_xlate()`.
- Dependencies/integration: platform driver under MAX7360 MFD with parent regmap; GPIO-port variant can build a custom `regmap_irq_chip` if `interrupt-controller` is present.
- Risks/study notes: number of usable GPOs depends on parent `keypad,num-columns`; IRQ mask sync loops over every pin and updates per-port config registers individually; column/GPO repartition changes keypad behavior, so this driver is tightly coupled to keypad configuration.
