# Research: sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32.h

Source group: `group-003060-a364e7933454`
Grouped report: `Docs/researches/groups/group-003060-a364e7933454_research.md`

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32.h`
- Shared STM32 pinctrl header describing DT/function encoding and the SoC pin database format.
- `STM32_PIN_NO`, `STM32_GET_PIN_NO`, and `STM32_GET_PIN_FUNC` define the `pinmux` cell packing used by the core DT parser.
- Function namespace is fixed: `STM32_PIN_GPIO`, `STM32_PIN_AF(0..15)`, `STM32_PIN_ANALOG`, and `STM32_PIN_RSVD`; `STM32_CONFIG_NUM` sizes the per-pin function table.
- `struct stm32_desc_pin` bundles one `pinctrl_pin_desc`, its complete function table, and optional package mask. `STM32_PIN` and `STM32_PIN_PKG` macros build these static descriptors in SoC files.
- `struct stm32_pinctrl_match_data` is the SoC-to-core contract: pin table, pin count, and booleans advertising secure, io-sync, and RIF capabilities.
- Integration role: consumed by SoC-specific STM32 pin database files and by the core implementation in `pinctrl-stm32.c`.
- Risk/study note: because each pin carries a full `STM32_CONFIG_NUM` function array, descriptor tables are large but allow the core to validate function legality precisely.
