# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-shx3.c

Source group: `group-003055-53672132faa5`
Grouped report: `Docs/researches/groups/group-003055-53672132faa5_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-shx3.c`
- Purpose: prototype SH-X3 pinmux description for the legacy `sh_pfc` framework.
- Important symbols/configuration: unlike the SH7757/778x files, there are no extra selector-bit enums; each pin is essentially GPIO or one fixed peripheral role. `pinmux_config_regs[]` uses four 32-bit combined registers (`PABCR`, `PCDCR`, `PEFCR`, `PGHCR`) that cover multiple ports at once. `pinmux_data_regs[]` similarly pack multiple ports into 32-bit data registers with padding zeros around the active fields.
- Dependencies: uses `<cpu/shx3.h>` and `sh_pfc.h`.
- Integration role: provides `shx3_pinmux_info`, which is enough for the shared `sh_pfc` layer to expose the prototype CPU’s pins and program direction/function bits.
- Risks: support is intentionally minimal and prototype-oriented. Irregular `PH` numbering (`PH5`..`PH0` only) and multi-port packed registers make index alignment easy to break if the enum order changes.
- Study notes: this is the simplest file in the set. There is no selector-register state machine to reason about; the main task is matching each mark to its port pin and then locating the corresponding slot in the packed 32-bit config/data register tables.
