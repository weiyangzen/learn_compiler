# Research: sources/bpf-next/drivers/mfd/atmel-smc.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/atmel-smc.c`
- Purpose: helper library for configuring Atmel/Microchip SMC/HSMC chip-select timing registers via regmap.
- Important symbols: exported `atmel_smc_cs_conf_*` setters/getters/apply helpers, internal `atmel_smc_cs_encode_ncycles()`, `atmel_hsmc_get_reg_layout()`, layout structs for `sama5d3` and `sama5d2`.
- Dependencies/config: `regmap`, timing/layout macros from `linux/mfd/syscon/atmel-smc.h`, OF compatible lookup for layout selection.
- Integration role: not a probe driver; provides reusable encoding logic and read/apply helpers for other drivers managing SMC timing registers.
- Risks: setter APIs return `-ERANGE` while still clamping to maximum encodable values, so callers must check return codes if exact timing matters.
- Study notes: the value here is the timing-field encoding logic, which abstracts datasheet-specific split MSB/LSB encodings.
