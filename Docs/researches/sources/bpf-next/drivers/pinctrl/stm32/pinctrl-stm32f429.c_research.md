# Research: sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32f429.c

Source group: `group-003061-78abfaafc663`
Grouped report: `Docs/researches/groups/group-003061-78abfaafc663_research.md`

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32f429.c`
Purpose: SoC-specific pinctrl description for STM32F429. The file is almost entirely a static pin/function table plus the minimal platform-driver glue needed to hand that table to the common STM32 pinctrl core.

Important symbols/configuration: `stm32f429_pins[]` is the authoritative mux database, built with `STM32_PIN`, `PINCTRL_PIN`, and `STM32_FUNCTION` macros from `pinctrl-stm32.h`. Alternate-function numbers are encoded directly in the table (`0` GPIO, `16` EVENTOUT, `17` ANALOG, others peripheral-specific). `stm32f429_match_data` packages `.pins` and `.npins = ARRAY_SIZE(...)`. `stm32f429_pctrl_match[]` binds DT compatible `st,stm32f429-pinctrl` to that match data. `stm32f429_pinctrl_driver` delegates probing to shared `stm32_pctl_probe`, and `arch_initcall(stm32f429_pinctrl_init)` registers the driver during early boot.

Dependencies/integration role: Depends on Linux platform-driver and OF match infrastructure plus the shared STM32 pinctrl core in `pinctrl-stm32.h`. This file’s only runtime role is to supply per-package/per-SoC mux metadata to the generic STM32 pinctrl driver.

Risks: There is essentially no logic here, so correctness lives in the data. Any wrong AF number, missing alternate function, mislabeled signal, or wrong DT compatible silently misroutes hardware. Because the table is large and repetitive, review risk is high for copy/paste mistakes and cross-SoC drift.

Study notes: F429 exposes dense mappings across GPIO, timers, USART/UART, SPI/I2S, ETH, FMC, DCMI, OTG, LCD, CAN, SDIO, and trace/debug pins. The common pattern is “large descriptor array + match data + OF match + shared probe,” which repeats across the STM32 family files.
