# Research: sources/bpf-next/drivers/input/touchscreen/da9052_tsi.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/da9052_tsi.c`
- Purpose: platform driver for DA9052 PMIC touchscreen interface with pen-down IRQ, TSI-ready IRQ, and delayed work to detect pen release.
- Important symbols: `da9052_ts_adc_toggle()` tracks ADC enable state; `da9052_ts_pendwn_irq()` switches IRQ masking from pen-down to ready; `da9052_ts_pen_work()` polls `TSI_LSB` for pen-up and repairs IRQ state.
- Configuration/dependencies: depends on DA9052 MFD register/IRQ helpers, delayed work, and raw input allocation; no DT parsing is visible here.
- Integration role: `probe()` configures GPIO/ADC/TSI registers, requests two PMIC IRQs, and registers an input device whose open/close paths only enable/disable pen detection and IRQs.
- Risks/study notes: close path manually rebalances nested `PENDOWN` IRQ disable/enable counts when ADC was active; release handling relies on polling plus a register write workaround for “quick pen down/up” IRQ loss.
