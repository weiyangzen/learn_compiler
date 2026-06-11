# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7723.c

Source group: `group-003054-b238ad969014`
Grouped report: `Docs/researches/groups/group-003054-b238ad969014_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7723.c`
- **Purpose:** SH7723 pinmux database in the same classic SH PFC style, but with a broader peripheral set and more uniform per-port GPIO coverage than SH7722.
- **Important symbols/configuration:** The enum adds per-pin function states like `PTA7_FN` alongside selector states such as `PSA15_PSA14_FN1`, `PSB9_PSB8_FN3`, `PSC11_PSC10_FN2`, and `PSD1_PSD0_FN2`. `pinmux_data[]` is the central mux matrix. `pinmux_config_regs[]` defines per-port mode registers `PACR`..`PZCR` and selector registers `PSELA`..`PSELD`. `pinmux_data_regs[]` defines the PADR/PBDR/.../PZDR data planes.
- **Dependencies:** Uses `linux/kernel.h`, `cpu/sh7723.h`, and the `sh_pfc.h` macro DSL for all pin/function/register descriptions.
- **Integration role:** Covers SCIF0-5, CEU, LCDC, IRQ, AUD, SDHI0/1, SIUA/SIUB, IRDA, VOU, KEYSC, MSIOF0/1, TSIF, FLCTL, DMAC, ADC, BSC, and ATAPI. The exported `sh7723_pinmux_info` is the sole handoff point to the generic pinctrl backend.
- **Risks:** Many pads are multiplexed through separate selector registers and are not symmetric as GPIOs; some are input-only or output-only in the tables. Because `PINMUX_DATA()` entries encode both selector state and pad function in one long list, copy/paste mistakes or duplicated bindings are easy to introduce and hard to spot.
- **Study notes:** This file is a good reference for the older Renesas pattern: `P?CR` chooses GPIO vs function on the port, then `PSEL*` chooses which peripheral wins. PTT/PTU/PTV sections are especially useful for understanding how SCIF, MSIOF, FLCTL, and VIO overlays are represented.
