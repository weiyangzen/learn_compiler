# Research: sources/bpf-next/drivers/gpio/gpio-it87.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-it87.c`
- Purpose: GPIO driver for IT87xx Super I/O chips using Super-I/O config space plus direct I/O port access.
- Important symbols/configuration: global singleton `it87_gpio_chip`; `superio_enter()/exit()` implement the configuration unlock sequence; chip type switch in init picks `io_base`, register ranges, simple-I/O support, and GPIO count; labels are dynamically generated as `it87_gpXY`.
- Dependencies/integration: module init scans Super-I/O ID registers directly on `REG/VAL` ports, then registers a gpiochip and reserves the GPIO I/O region; not a platform driver.
- Risks/study notes: uses non-devm raw resource management and manual cleanup; only one chip instance is supported; request path forces simple-I/O and input mode on export; behavior depends on undocumented per-chip register layouts baked into the switch.
