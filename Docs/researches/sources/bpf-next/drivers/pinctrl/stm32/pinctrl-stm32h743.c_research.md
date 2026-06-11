# Research: sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32h743.c

Source group: `group-003061-78abfaafc663`
Grouped report: `Docs/researches/groups/group-003061-78abfaafc663_research.md`

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32h743.c`
Purpose: SoC-specific pinctrl database for STM32H743. This is the same driver pattern as the F4/F7 files, but the function table reflects the more complex H7 peripheral set.

Important symbols/configuration: `stm32h743_pins[]` is the key artifact. It introduces many H7-era functions visible in the table: `HRTIM_*`, `LPUART1_*`, `CAN*_RXFD/TXFD`, `SAI4_*`, `SWPMI_*`, more `DFSDM_*`, comparator-linked break inputs like `TIM*_BKIN_COMP12`, richer FMC signal aliases (`FMC_DA*`), and additional timer/LPTIM routing. Standard registration remains unchanged: `stm32h743_match_data`, DT compatible `st,stm32h743-pinctrl`, `stm32h743_pinctrl_driver`, and `arch_initcall`.

Dependencies/integration role: Depends on the shared STM32 pinctrl framework and Linux OF/platform-driver infrastructure. This file is the H743-specific mux catalogue consumed by the generic `stm32_pctl_probe` path.

Risks: Highest complexity in this group. The H7 table has dense AF reuse, more timer break/comparator variants, FD-CAN naming, and more multifunction audio/control signals. That makes mislabeling or AF-number drift more likely and harder to detect. Since the file contains only static data, there are no guards against inconsistent or duplicated entries.

Study notes: H743 shows the scalability of the descriptor approach: the same `stm32_desc_pin` model covers much richer silicon without changing file structure. When studying, group pins by subsystem families rather than by port line; otherwise the table is too repetitive to reason about efficiently.
