# Research: sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32f469.c

Source group: `group-003061-78abfaafc663`
Grouped report: `Docs/researches/groups/group-003061-78abfaafc663_research.md`

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32f469.c`
Purpose: Same structure as F429, but for STM32F469, with a different mux table reflecting this SoC’s expanded peripheral set.

Important symbols/configuration: `stm32f469_pins[]` is the core asset. It keeps the same macro-based schema and common AF conventions, but adds F469-specific functions visible in the table such as `QUADSPI_*`, `DSIHOST_TE`/`DSI_TE`, and more LCD overlays on pins that differ from F429. Registration flow is unchanged: `stm32f469_match_data`, OF compatible `st,stm32f469-pinctrl`, `stm32f469_pinctrl_driver`, and `arch_initcall`.

Dependencies/integration role: Same shared dependencies as the other STM32 pinctrl descriptions. This file integrates only through `stm32_pctl_probe`, which must understand the descriptor format defined in `pinctrl-stm32.h`.

Risks: Data accuracy is again the main risk. One visible wrinkle is that the descriptor list is sparse near the end: pin numbers jump from `PJ5` (`149`) to `PJ12` (`156`), and later to `PK3` (`163`), so the array is not numerically contiguous even though `.npins` uses descriptor count. Any code that assumes contiguous local numbering would be wrong; the shared core must rely on stored pin numbers inside each descriptor, not array index. As with the other files, SoC-to-SoC copy divergence is easy to miss in review.

Study notes: Compared with F429, this table clearly adds richer display/QSPI support and some remapped LCD/DSI-related functions. The file is a good example of how STM32 pinctrl support is factored: no policy here, only a declarative SoC database.
