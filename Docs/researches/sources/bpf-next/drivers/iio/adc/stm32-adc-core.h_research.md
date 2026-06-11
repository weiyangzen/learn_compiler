# Research: sources/bpf-next/drivers/iio/adc/stm32-adc-core.h

Source group: `group-001935-28a9461edaa5`
Grouped report: `Docs/researches/groups/group-001935-28a9461edaa5_research.md`

## `sources/bpf-next/drivers/iio/adc/stm32-adc-core.h`
- Purpose: register/bitfield ABI header shared by STM32 ADC core and instance drivers.
- Important symbols/config: defines per-family register offsets (`STM32F4_*`, `STM32H7_*`, `STM32MP1_*`, `STM32MP13_*`), common constants like `STM32_ADC_MAX_ADCS`, and `struct stm32_adc_common` carrying shared MMIO base, physical base, analog clock rate, reference voltage, and common spinlock.
- Dependencies/integration: included by both `stm32-adc-core.c` and `stm32-adc.c`; this header is the contract that keeps family-specific register programming synchronized across the split driver architecture.
- Risks: many masks/shifts are reused across families with slight semantic differences, so misuse of the wrong `regspec` against a family would silently program bad fields. The header intentionally encodes hardware knowledge but no validation logic.
- Study notes: reading this header first helps decode the later `regspec` tables in `stm32-adc.c`; the tables are mostly structured projections of these constants.
