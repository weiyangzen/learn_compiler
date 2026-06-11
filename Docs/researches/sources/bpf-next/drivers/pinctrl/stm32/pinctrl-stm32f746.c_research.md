# Research: sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32f746.c

Source group: `group-003061-78abfaafc663`
Grouped report: `Docs/researches/groups/group-003061-78abfaafc663_research.md`

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32f746.c`
Purpose: SoC-specific pinctrl database for STM32F746, again using the common STM32 pinctrl core.

Important symbols/configuration: `stm32f746_pins[]` encodes the alternate-function matrix. Compared with the F4 files, visible additions include `SAI2_*`, `SPDIFRX_*`, `LPTIM1_*`, `HDMI_CEC`, `SDMMC1_*`, and more explicit `I2S1_*`/`I2S2_*` signal naming. Glue objects are standard: `stm32f746_match_data`, OF compatible `st,stm32f746-pinctrl`, platform driver using `stm32_pctl_probe`, and `arch_initcall`.

Dependencies/integration role: Same Linux headers and same dependency on `pinctrl-stm32.h` for struct/macro definitions and the shared probe routine. The file contributes no standalone behavior beyond registering the F746 description with the driver core.

Risks: Table-driven code means functional bugs will present as incorrect hardware muxing rather than obvious software failures. Newer peripherals like SAI, SPDIFRX, LPTIM, and SDMMC widen the validation surface. Naming consistency matters because bindings and debug output likely expose these function strings directly.

Study notes: F746 is a transition point toward richer multimedia and low-power peripheral coverage. The important reading strategy is to compare it against F429/F469 and note which AF slots are reused for newer blocks rather than treating each line as independent.
