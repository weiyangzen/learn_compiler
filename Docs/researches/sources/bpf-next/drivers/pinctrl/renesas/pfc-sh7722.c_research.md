# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7722.c

Source group: `group-003054-b238ad969014`
Grouped report: `Docs/researches/groups/group-003054-b238ad969014_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7722.c`
- **Purpose:** SoC-specific pin-function controller description for SH7722. It is pure data: pin IDs, alternate-function mappings, MMIO register layouts, and the final `sh7722_pinmux_info` descriptor consumed by the Renesas SH PFC core.
- **Important symbols/configuration:** The main enum partitions IDs into `PINMUX_DATA_*`, `PINMUX_INPUT_*`, `PINMUX_OUTPUT_*`, `PINMUX_MARK_*`, and `PINMUX_FUNCTION_*`. Core tables are `pinmux_data[]`, `pinmux_pins[]`, `pinmux_func_gpios[]`, `pinmux_config_regs[]`, and `pinmux_data_regs[]`. Configuration registers include per-port mode registers (`PACR`..`PZCR`), selector registers (`PSELA`..`PSELE`-style names here as `PSELA`..`PSELE` equivalents plus `PSELB`, `PSELC`, `PSELD`, `PSELE`), Hi-Z control (`HIZCR*`), and mux mode selects like `MSELCRB`.
- **Dependencies:** Relies on `cpu/sh7722.h` for platform context and `sh_pfc.h` macros/types such as `PINMUX_DATA`, `PINMUX_CFG_REG(_VAR)`, `PINMUX_DATA_REG`, `PINMUX_GPIO`, `GPIO_FN`, `struct sh_pfc_soc_info`, and `struct pinmux_cfg_reg`.
- **Integration role:** Encodes routing for SCIF/SIO, CEU video input, LCDC, BSC/SBSC memory bus, IRQ lines, SDHI, SIU/SIOF audio, SIM/TSIF/IRDA/TPU, FLCTL NAND, and KEYSC. The generic PFC driver uses the final descriptor to translate pinctrl requests into register writes at the hard-coded physical addresses.
- **Risks:** This is a hand-maintained crossbar with many sparse/reserved slots and multi-register dependencies. A single wrong token can silently reroute hardware. Several functions also share pads across unrelated subsystems like VIO, LCDC, SCIF, and FLCTL, so board-level mux choices are tightly coupled.
- **Study notes:** Best way to read it is to trace one signal end-to-end: mark in `pinmux_data[]`, required selector tokens, owning `P?CR`/`PSEL*`/`HIZ*` register entry, then the final `sh7722_pinmux_info` export.
