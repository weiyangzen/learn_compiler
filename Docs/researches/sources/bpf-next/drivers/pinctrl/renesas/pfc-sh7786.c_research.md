# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7786.c

Source group: `group-003055-53672132faa5`
Grouped report: `Docs/researches/groups/group-003055-53672132faa5_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7786.c`
- Purpose: legacy `sh_pfc` SoC descriptor for SH7786, structurally similar to SH7785 but with a different pin population and a larger dual-selector space.
- Important symbols/configuration: the function-ID block includes `P1MSEL14..0` and `P2MSEL15..0`, which drive many of the alternate-function choices. `pinmux_data[]` captures several multi-way muxes, especially on `PF`, `PH`, and `PJ`, where the same physical pins can be audio, SD, DMA, serial, or interrupt signals depending on selector combinations. `pinmux_config_regs[]` declares both per-port mode registers and `P1MSELR`/`P2MSELR`.
- Dependencies: depends on `<cpu/sh7786.h>` plus `sh_pfc.h`.
- Integration role: exported `sh7786_pinmux_info` is consumed by the shared SuperH pinctrl core; this file itself only declares the register map and mux graph.
- Risks: manual encoding complexity is high because some pins have 3- or 4-way choices expressed by combinations of `P1MSELx`/`P2MSELx` bits, not by a single selector. Irregular ports (`PE` has 2 pins, `PG` has 3, `PJ` has 7) also create reserved padding in config/data registers that must stay aligned with the enums.
- Study notes: the easiest way to understand this file is by port clusters: `PA`..`PC` are display/Ethernet/HSPI-oriented, `PF` is HAC/SSI/SDIF1, `PH` is SDIF0/SCIF0/IRL, and `PJ` is SCIF4/5, CE2, DRAK, and SSI3.
