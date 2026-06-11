# Research: sources/bpf-next/arch/arm64/boot/dts/tesla/fsd-pinctrl.h

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/tesla/fsd-pinctrl.h`
Purpose: DT binding header for Tesla FSD pinctrl properties. It defines symbolic values for pull resistors, drive strength, and mux function selection.

Important symbols/configuration: `FSD_PIN_PULL_*`, `FSD_PIN_DRV_*`, and `FSD_PIN_FUNC_*`; `FSD_PIN_FUNC_EINT`/`FSD_PIN_FUNC_F` alias the external interrupt function to `0xf`. Integration role is to keep DTS pinctrl entries readable and consistent with the Tesla/Samsung pin controller driver.

Risks/study notes: unlike MediaTek pinfunc headers, this file defines generic field values rather than per-pin mux encodings. The `FUNC_F` alias is a convenience but may obscure when a DT is selecting external interrupt mode rather than a generic alternate function.
