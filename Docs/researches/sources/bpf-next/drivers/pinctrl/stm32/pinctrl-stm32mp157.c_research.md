# Research: sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32mp157.c

Source group: `group-003062-5d27416af0b3`
Grouped report: `Docs/researches/groups/group-003062-5d27416af0b3_research.md`

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32mp157.c`
- Purpose: STM32MP157 pinctrl description file for both the main pin controller and the separate Z-bank controller.
- Important symbols: `stm32mp157_pins[]` and `stm32mp157_z_pins[]` use `STM32_PIN_PKG(...)`, so each pin carries package availability bits such as `STM32MP_PKG_AA|AC|AB|AD`; `stm32mp157_match_data` and `stm32mp157_z_match_data` feed two compatibles, `"st,stm32mp157-pinctrl"` and `"st,stm32mp157-z-pinctrl"`.
- Dependencies: same shared STM32 core as MP135; package gating and function decoding are delegated to logic in `pinctrl-stm32.h`/common code.
- Integration role: splits the SoC into two DT-addressable controllers, with the main bank using normal GPIO IDs and the Z bank using IDs `400+` (`PZ0`..`PZ7`). Registration is built-in via `arch_initcall()`.
- Risks: package masks are critical ABI-like data for board DTs; a wrong package bitmap can advertise impossible muxes. The main/Z split also means DT compatibles must target the correct controller block.
- Study notes: compared with MP135, this file adds package-awareness and pervasive `EVENTOUT` alternate function entries, but does not set extra match-data flags such as `secure_control`.
