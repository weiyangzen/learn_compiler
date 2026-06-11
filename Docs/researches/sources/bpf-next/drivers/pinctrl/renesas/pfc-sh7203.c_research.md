# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7203.c

Source group: `group-003052-c1ddf23d3c3f`
Grouped report: `Docs/researches/groups/group-003052-c1ddf23d3c3f_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7203.c`
Purpose: Pinmux definition for the older `SH7203` CPU, modeling GPIO data pins, input/output direction control, alternate-function modes, and the register layout needed by the legacy `sh_pfc` core.

Important symbols/configuration:
- The main `enum` partitions IDs into `PINMUX_DATA_*`, `PINMUX_INPUT_*`, `PINMUX_OUTPUT_*`, `PINMUX_FUNCTION_*`, and `PINMUX_MARK_*`.
- Port mode selectors such as `PB12MD_*`, `PD7MD_*`, `PE1MD_*`, `PF7MD_*` represent the encoded alternate-function values written into control registers.
- `pinmux_data[]` ties each logical mark to the required mode bits and direction constraints, e.g. `FORCE_IN`/`FORCE_OUT` for mux options that cannot behave as generic bidirectional GPIO.
- `pinmux_pins[]` lists physical GPIO-capable pins across ports A-F; `pinmux_func_gpios[]` enumerates exported function GPIO names.
- `pinmux_config_regs[]` models the mode/direction registers (`PBCR*`, `PCCR*`, `PDCR*`, `PECR*`, `PFCR*`, `*IOR*`, `IFCR`) with exact addresses and bit encodings.
- `pinmux_data_regs[]` maps the live data registers (`PADRL`, `PBDRL`, etc.) used for GPIO reads/writes.
- `sh7203_pinmux_info` is the exported SoC descriptor.

Dependencies:
- Includes `linux/kernel.h`, CPU-specific definitions from `<cpu/sh7203.h>`, and `sh_pfc.h`.
- Relies on generic `sh_pfc` macros like `PINMUX_DATA`, `PINMUX_CFG_REG*`, `PINMUX_DATA_REG`, `PINMUX_GPIO`, and `GPIO_FN`.

Integration role:
- Supplies the legacy SuperH pinctrl backend with all SH7203-specific mux and GPIO metadata. Consumers are generic GPIO/pinctrl code plus board support selecting functions such as BSC, TMU, SCIF, SSI, FLCTL, and LCDC.

Risks:
- Very dense manual tables make mode-bit transcription errors easy; one wrong `PBxMD_*` pairing can misconfigure hardware without compile-time detection.
- Several functions share the same pads with incompatible direction requirements; `FORCE_IN`/`FORCE_OUT` entries are critical and easy to overlook when extending the table.
- The file contains at least one visible suspicious mapping/comment pattern in the PB I2C/PINT/IRQ area, so cross-checking against the hardware manual matters before reusing or editing.

Study notes:
- This older style is flatter than the R-Car files: no named pin groups/functions, just raw data/mode tables plus function-GPIO exports.
- The fastest way to understand it is to follow one port end-to-end: enum IDs, `pinmux_data[]` bindings, `pinmux_pins[]`, then the corresponding `*CR*` and `*DR*` register definitions.
- BSC and PF multiplexing are good examples of how one pin can switch between bus, serial, LCD, and timer functions via small mode fields.
