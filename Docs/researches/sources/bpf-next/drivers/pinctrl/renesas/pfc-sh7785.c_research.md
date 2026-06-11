# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7785.c

Source group: `group-003055-53672132faa5`
Grouped report: `Docs/researches/groups/group-003055-53672132faa5_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7785.c`
- Purpose: legacy `sh_pfc` pinmux database for SH7785. It describes pin IDs, muxable functions, selector bits, GPIO exposure, and hardware register encoding, then exports `sh7785_pinmux_info`.
- Important symbols/configuration: `P1MSEL*` and `P2MSEL*` entries in the function-ID range are the key selector controls. `pinmux_data[]` maps each mark to a port pin plus zero or more selector bits. `pinmux_config_regs[]` contains ordinary `PxCR` direction/function registers and selector registers `P1MSELR`/`P2MSELR`; several ports use `PINMUX_CFG_REG_VAR` because the register has reserved holes or nonuniform field placement.
- Dependencies: uses `<cpu/sh7785.h>` and the shared `sh_pfc.h` descriptor/macro layer.
- Integration role: supplies the static topology the generic Renesas SuperH pinctrl core needs to register pins/functions and program mux bits.
- Risks: this is another dense hand-built table, so copy/paste drift is the main failure mode. The most complex spots are pins whose function depends on multiple selector bits, for example `PH*`, `PJ*`, `PK*`, `PL*`, and the selector-only “misc” functions at the end of `pinmux_data[]` (`SCIF2_RXD`, `MRESETOUT`, `IRQOUT`) which are easy to overlook during maintenance.
- Study notes: SH7785 differs from simpler tables because some functions are not “pin-only”; they also depend on `P1MSELR`/`P2MSELR`. Read those selector definitions alongside each `PINMUX_DATA(...)` entry rather than treating `*_FN` alone as sufficient.
