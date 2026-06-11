# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7269.c

Source group: `group-003053-319ed7afc7de`
Grouped report: `Docs/researches/groups/group-003053-319ed7afc7de_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7269.c`
Purpose: static SoC pinmux description for SH7269. It enumerates GPIO/data/input/output/function states, names all alternate-function “marks”, maps them into `pinmux_data[]`, declares GPIO-capable pins in `pinmux_pins[]`, exposes function GPIOs in `pinmux_func_gpios[]`, and binds everything to hardware register layouts in `pinmux_config_regs[]`/`pinmux_data_regs[]` for `sh7269_pinmux_info`.

Important symbols/configuration: the large `enum` is the ABI for every later table; `PINMUX_DATA(...)` entries connect logical marks to mode selectors like `PB22MD_*`; `PINMUX_CFG_REG[_VAR]` encodes register addresses, bit widths, and selector ordering; `PINMUX_DATA_REG` maps data-register bits to per-pin data IDs. Port H is explicitly special-cased as lacking a normal data register, and Port I is absent from the device.

Dependencies/integration: depends almost entirely on `sh_pfc.h` macros/types and `cpu/sh7269.h`. Integration is old-style Renesas PFC wiring through `const struct sh_pfc_soc_info sh7269_pinmux_info`, with no higher-level pin groups/functions array; consumers appear to use direct function GPIO IDs plus config/data register descriptions.

Risks: this file is table-heavy and correctness is fragile. Visible hazards include the explicit TODOs about `PG17`/`PG16` mode-field width ambiguity, duplicated mode aliases on shared clocks/signals, and at least one suspicious selector mismatch: `PG20` maps `LCD_DATA20_PG20_MARK` using `PG21MD_010` instead of `PG20MD_010`. Port H also has `PHx_DATA` enums but no matching `PINMUX_DATA_REG`, so handling relies on external core assumptions.

Study notes: read it in layers: enum IDs first, then `pinmux_data[]` for mux meaning, then `pinmux_config_regs[]` for actual register encoding. The BSC/LCD/video/audio/can blocks are multiplexed across the same ports, so conflicts are best understood from contiguous port sections rather than by peripheral name.
