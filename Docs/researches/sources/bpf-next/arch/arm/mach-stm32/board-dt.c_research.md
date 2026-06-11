# Research: sources/bpf-next/arch/arm/mach-stm32/board-dt.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-stm32/board-dt.c`
- Purpose: DT machine descriptor covering multiple STM32 MCU/MPU compatibles.
- Important symbols: `stm32_compat[]`; `DT_MACHINE_START(STM32DT, ...)`; `restart = armv7m_restart` only for single-core ARMv7-M builds.
- Dependencies/integration: depends on generic DT platform code and optional ARMv7-M restart helper.
- Risks/study notes: this file is intentionally thin; per-SoC behavior must come from drivers and DT, not from machine-specific runtime logic here.
