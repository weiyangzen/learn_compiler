# Research: sources/bpf-next/include/dt-bindings/gpio/amlogic,t7-periphs-pinctrl.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/gpio/amlogic,t7-periphs-pinctrl.h`
Purpose: GPIO number mapping for the Amlogic T7 peripheral pin controller. Important symbols are contiguous `GPIO*_*` constants grouped by bank (`B`, `C`, `X`, `W`, `D`, `E`, `Z`, `T`, `M`, `Y`, `H`) plus `GPIO_TEST_N`. Dependencies/integration: DT pinctrl/gpio consumers use these numbers as line offsets exposed by the peripheral GPIO controller. Risks/study notes: this is a single flat numbering across banks, so bank-local numbering assumptions are wrong; `GPIO_TEST_N` is included as a normal line index.
