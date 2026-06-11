# Research: sources/bpf-next/drivers/iio/adc/stm32-adc.c

Source group: `group-001935-28a9461edaa5`
Grouped report: `Docs/researches/groups/group-001935-28a9461edaa5_research.md`

## `sources/bpf-next/drivers/iio/adc/stm32-adc.c`
- Purpose: per-instance STM32 ADC IIO driver handling channel description, scan sequencing, single-shot reads, buffered capture, DMA/PIO data paths, trigger routing, differential channels, oversampling, and calibration-aware prepare/unprepare flows.
- Important symbols/config: `stm32_adc_cfg` is the per-family strategy table; `stm32_adc_regspec` maps generic operations onto family registers/bitfields. Channel parsing supports both legacy flat properties and child-node based descriptions, including differential pairs and internal channels (`vrefint`, `vbat`, `vddcore`, etc.).
- Dependencies/integration: relies on `stm32_adc_common` from the core driver, IIO triggered buffers, optional DMA `"rx"`, runtime PM, nvmem cell `"vrefint"`, STM32 timer/lptimer triggers, and family-specific calibration/power-up paths. Probe obtains its logical IRQ from the core-driver-created IRQ domain.
- Risks: processed `vrefint` reads compute `3300 * cal / raw`, so only the internal-reference channel meaningfully supports `IIO_CHAN_INFO_PROCESSED`; other processed reads are rejected. The H7/MP1 calibration path is complex and stateful; failures during save/restore of linear calibration factors can leave the ADC enabled but incorrectly calibrated.
- Study notes: there are effectively two data planes: PIO/IRQ for single conversions and no-DMA triggered buffering, and cyclic DMA for high-rate buffered scans. The code is table-driven enough that understanding `stm32_adc_cfg` + `stm32_adc_regspec` is the key to understanding family differences.
