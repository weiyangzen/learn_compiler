# Research: sources/bpf-next/drivers/iio/adc/spear_adc.c

Source group: `group-001935-28a9461edaa5`
Grouped report: `Docs/researches/groups/group-001935-28a9461edaa5_research.md`

## `sources/bpf-next/drivers/iio/adc/spear_adc.c`
- Purpose: ST SPEAr ADC driver covering SPEAr600 and earlier SPEAr3xx layout differences for single-shot voltage reads.
- Important symbols/config: dual register-layout structs (`adc_regs_spear3xx` and `adc_regs_spear6xx`) are accessed through helper wrappers to hide offset differences. `spear_adc_set_clk()` derives low/high clock phases from APB clock and requested sampling frequency.
- Dependencies/integration: platform MMIO, IRQ completion, enabled clock, DT properties `sampling-frequency`, optional `average-samples`, and optional `vref-external`.
- Risks: raw reads wait on `completion` with no timeout, so a lost interrupt can block indefinitely. `spear_adc_write_raw()` only validates frequency range, not whether the resulting divider gives an exact or hardware-optimal clock.
- Study notes: the conversion command is packed entirely into the status register: channel number, averaging, vref source, enable, and start bit are all written at once.
