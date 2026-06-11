# Research: sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32f769.c

Source group: `group-003061-78abfaafc663`
Grouped report: `Docs/researches/groups/group-003061-78abfaafc663_research.md`

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32f769.c`
Purpose: SoC-specific STM32F769 pinctrl description, following the same declarative structure but with a broader peripheral map than F746.

Important symbols/configuration: `stm32f769_pins[]` is the primary content. Visible additions/changes versus F746 include `MDIOS_*`, `CAN3_*`, `DFSDM_*`, `SDMMC2_*`, `DSI_TE`, and extra remaps for UART/I2C/SPI/LCD. The support objects remain boilerplate: `stm32f769_match_data`, `stm32f769_pctrl_match[]` for `st,stm32f769-pinctrl`, a platform driver whose `.probe` is `stm32_pctl_probe`, and `arch_initcall`.

Dependencies/integration role: Same OF/platform-driver path and same dependency on the common STM32 pinctrl header/core. The common core is responsible for turning this descriptor table into actual pinctrl/pinmux operations.

Risks: This is one of the richest tables in the set, so surface area for wrong AF assignments is larger. The file mixes many overlapping subsystems on the same pins: Ethernet, display, QSPI, DFSDM, SDMMC, CAN, audio, and debug/trace. That increases the chance of subtle board bring-up problems if even one function label or AF number is off. Review should watch especially for near-duplicate lines copied from F746 and then partially edited.

Study notes: F769 extends the F7-family data model rather than changing the architecture. The new value in studying it is understanding how higher-end SoCs pack additional interfaces into the same shared descriptor format without adding file-local logic.
