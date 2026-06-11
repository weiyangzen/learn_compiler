# Research: sources/bpf-next/drivers/regulator/stm32-booster.c

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/stm32-booster.c`
- Purpose: ST booster regulator driver for two hardware variants: STM32H7 and STM32MP1.
- Key symbols/config: two descriptors share the same fixed 3.3V rail but differ in enable implementation; H7 uses normal regmap bit update on `STM32H7_SYSCFG_PMCR`, while MP1 writes dedicated set/clear registers through custom `enable`/`disable` callbacks.
- Dependencies/integration/risk notes: probe obtains a syscfg regmap from DT phandle `st,syscfg`, selects variant descriptor via `of_match` `.data`, and registers a single regulator with DT init data; risk is low, mostly centered on correct syscon phandle wiring and the fact that `is_enabled` for MP1 still reads `enable_reg` from the set register descriptor.
