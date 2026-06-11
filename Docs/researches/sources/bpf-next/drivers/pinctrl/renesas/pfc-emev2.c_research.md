# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-emev2.c

Source group: `group-003037-35f758ed7a43`
Grouped report: `Docs/researches/groups/group-003037-35f758ed7a43_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-emev2.c`
- Purpose: Emma Mobile EV2 SoC pinmux table file defining pins, marks, groups, functions, and configuration-register layouts for the shared SH PFC core.
- Important symbols: macro generators (`CPU_ALL_PORT`, `CPU_ALL_NOGP`, `EMEV_MUX_PIN`), the big enum ranges (`PINMUX_DATA_BEGIN/END`, `PINMUX_FUNCTION_BEGIN/END`, `PINMUX_MARK_BEGIN/END`), `pinmux_pins`, `pinmux_data`, `pinmux_groups`, `pinmux_functions`, `pinmux_config_regs`, and exported `emev2_pinmux_info`.
- Dependencies: purely table-driven and built on `sh_pfc.h` macros like `PINMUX_DATA`, `PINMUX_IPSR_NOFN`, `SH_PFC_PIN_GROUP`, `BUS_DATA_PIN_GROUP`, and `PINMUX_CFG_REG`.
- Integration role: feeds `core.c` everything needed to translate logical functions into writes to `GPSR*` and `CHG_PINSEL_*` registers. This file is selected by `CONFIG_PINCTRL_PFC_EMEV2` and matched by `renesas,pfc-emev2`.
- Risks: maintenance complexity is high because the same hardware fact is repeated across enums, `pinmux_data`, groups, function lists, and config-register tables. A mismatch in any one layer can silently break muxing or trigger debug-table validation failures.
- Study notes: the visible file focuses on mux selection, not richer pinconf. The comment on `pinmux_pins` explicitly says no config flags are recorded because this driver does not handle pinconf here. It also models pins without GPIO ports separately (`PIN_NOGP`), which matters for range construction in the common core.
