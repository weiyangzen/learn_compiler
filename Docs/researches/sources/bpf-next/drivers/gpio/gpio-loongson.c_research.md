# Research: sources/bpf-next/drivers/gpio/gpio-loongson.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-loongson.c`
- Purpose: minimal Loongson-2F/3A/3B GPIO driver using architecture-provided global registers/macros.
- Important symbols/configuration: `LOONGSON_GPIODATA` read/write register carries outputs in low bits and inputs offset by `LOONGSON_GPIO_IN_OFFSET`; `LOONGSON_GPIOIE` bit controls input-vs-output direction; GPIO count is compile-time selected between 4 and 16.
- Dependencies/integration: platform driver self-instantiated at `postcore_initcall`; depends on architecture header `loongson.h` for register macros rather than discovered resources.
- Risks/study notes: fixed base `0` and manual `gpiochip_add_data()` without devm; no IRQ support; locking is a single global spinlock around register accesses.
