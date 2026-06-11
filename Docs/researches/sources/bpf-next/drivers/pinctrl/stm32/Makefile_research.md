# Research: sources/bpf-next/drivers/pinctrl/stm32/Makefile

Source group: `group-003060-a364e7933454`
Grouped report: `Docs/researches/groups/group-003060-a364e7933454_research.md`

## `sources/bpf-next/drivers/pinctrl/stm32/Makefile`
- Build rules for STM32 pinctrl support.
- `pinctrl-stm32.o` is the shared core for normal STM32 GPIO-bank-based controllers.
- Individual SoC objects such as `pinctrl-stm32mp157.o` contribute pin databases/match data.
- `pinctrl-stm32-hdp.o` is built independently under `CONFIG_PINCTRL_STM32_HDP`.
- Integration role: encodes the split between the reusable core and SoC-specific descriptor objects.
