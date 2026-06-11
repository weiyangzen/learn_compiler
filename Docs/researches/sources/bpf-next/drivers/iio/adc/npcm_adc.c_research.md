# Research: sources/bpf-next/drivers/iio/adc/npcm_adc.c

Source group: `group-001933-dfc0ba2c5fd2`
Grouped report: `Docs/researches/groups/group-001933-dfc0ba2c5fd2_research.md`

## `sources/bpf-next/drivers/iio/adc/npcm_adc.c`
- Purpose: Nuvoton NPCM platform ADC driver with interrupt-driven single-conversion reads, optional external Vref, and SoC-specific resolution/reference data.
- Important symbols/config: `struct npcm_adc_info` defines `data_mask`, internal reference, and resolution for 7xx vs 8xx families; `npcm_adc_read()` selects a channel, starts conversion, waits on `wq`, and hard-resets the block on timeout; `npcm_adc_read_raw()` exposes raw, `FRACTIONAL_LOG2` scale, and computed sample frequency from the divider field.
- Dependencies: MMIO, platform IRQ, clock, reset control, optional regulator `"vref"`.
- Integration role: SoC ADC block driver for `nuvoton,npcm750-adc` and `nuvoton,npcm845-adc`, registered as an IIO direct-mode voltage source with eight channels.
- Risks/study notes: probe computes `adc_sample_hz` from the current divider register but never programs the clock itself; error path calls `clk_disable_unprepare()` even though the clock was fetched with `devm_clk_get()` and never explicitly enabled in this file, so lifecycle expectations come from elsewhere; conversion timeout recovery resets the ADC and immediately re-enables/start-converts, which may hide persistent faults.
