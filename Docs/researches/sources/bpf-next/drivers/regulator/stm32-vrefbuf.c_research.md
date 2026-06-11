# Research: sources/bpf-next/drivers/regulator/stm32-vrefbuf.c

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/stm32-vrefbuf.c`
- Purpose: STM32 VREFBUF regulator driver exposing the on-chip reference buffer as a switchable selectable-voltage regulator.
- Key symbols/config: `stm32_vrefbuf` stores MMIO base, clock, and device; voltage table has four fixed outputs selected by `STM32_VRS`; enable clears high-impedance, sets `STM32_ENVR`, and polls `STM32_VRR`; runtime PM and clock gating are wrapped around every operation.
- Dependencies/integration/risk notes: probe sets up runtime PM autosuspend, prepares the peripheral clock, and registers the regulator with explicit unregister path in `remove`; integration relies on direct MMIO plus runtime PM rather than regmap; risks include the non-devm `regulator_register()`/`regulator_unregister()` lifecycle, timing assumptions in the startup poll, and repeated pm-runtime round-trips in simple getters/setters.
