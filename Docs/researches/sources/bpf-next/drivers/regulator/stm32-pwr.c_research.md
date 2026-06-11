# Research: sources/bpf-next/drivers/regulator/stm32-pwr.c

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/stm32-pwr.c`
- Purpose: MMIO-backed regulator driver for STM32 PWR internal rails `reg11`, `reg18`, and `usb33`.
- Key symbols/config: `stm32_pwr_reg` stores mapped base plus per-rail ready bit; custom enable/disable callbacks manipulate `REG_PWR_CR3` and poll either ready or enable state with 20ms timeout; descriptors are fixed-voltage, enable-only regulators.
- Dependencies/integration/risk notes: platform probe maps one memory resource and allocates one small private struct per regulator before registration; integration is local to the SoC PWR block, with no regmap layer; main risks are polling semantics tied to register behavior and repeated allocation/config reuse inside the loop.
