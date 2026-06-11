# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7757.c

Source group: `group-003055-53672132faa5`
Grouped report: `Docs/researches/groups/group-003055-53672132faa5_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7757.c`
- Purpose: static SoC description for the legacy `sh_pfc` core for SH7757 B0; it enumerates every GPIO pin, alternate-function mark, selector bit, config register, and data register, then exports `sh7757_pinmux_info`.
- Important symbols/configuration: the big `enum` defines ID spaces for raw pin data, input/output modes, pin-function states, `PS0`..`PS8` selector bits, and user-visible marks like `IRQ15_MARK` or `RMII0_TXD1_MARK`. `pinmux_data[]` is the real mux matrix. `pinmux_config_regs[]` models `PACR`..`PZCR` plus `PSEL0`..`PSEL8`; `pinmux_data_regs[]` models `PADR`..`PZDR`.
- Dependencies: relies on `<cpu/sh7757.h>` for platform-facing names and on `sh_pfc.h` macros/types such as `PINMUX_DATA`, `PINMUX_CFG_REG`, `PINMUX_CFG_REG_VAR`, `PINMUX_DATA_REG`, `PINMUX_GPIO`, `GPIO_FN`, and `struct sh_pfc_soc_info`.
- Integration role: this file has no runtime logic; the core pinctrl driver consumes `sh7757_pinmux_info` to expose GPIOs/functions and to program the register layouts declared here.
- Risks: the file is highly manual and several entries look internally inconsistent. Visible examples are missing `PINMUX_DATA(PTM7_DATA, PTM7_IN, PTM7_OUT)` despite `PTM7` being otherwise declared, duplicate selector use for both `RAC_TXD_MARK` and `TXD2_MARK` on `PTL0`, and duplicate `PS6_0_FN1` use for both `A16_MARK` and `EVENT6_MARK` on `PTV0`. `PTP` is also half-supported: pins/data regs exist, but its config-reg block is compiled out under `#if 0`.
- Study notes: treat this as declarative hardware metadata. When tracing one signal, follow it across the `MARK` enum, `pinmux_data[]`, the per-pin `PINMUX_GPIO()` list, and the relevant `PSELx`/`PxCR` register entry.
