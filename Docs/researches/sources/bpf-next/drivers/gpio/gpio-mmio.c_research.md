# Research: sources/bpf-next/drivers/gpio/gpio-mmio.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mmio.c`
- Purpose: Core generic implementation for simple memory-mapped GPIO controllers plus an optional generic platform driver (`basic-mmio-gpio`).
- Important symbols/configuration: width-specific read/write accessors; mirrored-bit handling via `be_bits`; cached shadow state `sdata`/`sdir`; `gpio_generic_chip_init()` and config flags such as `GPIO_GENERIC_BIG_ENDIAN`, `GPIO_GENERIC_NO_OUTPUT`, `GPIO_GENERIC_READ_OUTPUT_REG_SET`, `GPIO_GENERIC_UNREADABLE_REG_*`, `GPIO_GENERIC_PINCTRL_BACKEND`.
- Dependencies/integration: heavily reused by many drivers in this subset; optional platform frontend looks up named resources `dat/set/clr/dirout/dirin` and device properties like `label`, `no-output`, `gpio-mmio,base`.
- Risks/study notes: behavior depends strongly on config flags and on whether direction/output registers are readable; shadow caches are authoritative for unreadable hardware; big-endian mirrored `get_multiple()` is supported, but combined “mirrored bits + readable set register” is intentionally not optimized.
