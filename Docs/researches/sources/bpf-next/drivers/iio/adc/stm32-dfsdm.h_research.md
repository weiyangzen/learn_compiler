# Research: sources/bpf-next/drivers/iio/adc/stm32-dfsdm.h

Source group: `group-001936-4fbe2c521ed6`
Grouped report: `Docs/researches/groups/group-001936-4fbe2c521ed6_research.md`

## `sources/bpf-next/drivers/iio/adc/stm32-dfsdm.h`
- Purpose: shared register map, bitfield macros, enums, and common structs for the STM32 DFSDM core/ADC drivers.
- Important symbols/configuration: register offset macros for channels, filters, and ID block; `DFSDM_CR1/CR2/FCR/...` field helpers; `enum stm32_dfsdm_sinc_order`; `stm32_dfsdm_filter_osr`, `stm32_dfsdm_filter`, `stm32_dfsdm_channel`, and exported `stm32_dfsdm` container; SPI clock source enum and exported `stm32_dfsdm_start_dfsdm()/stop_dfsdm()`.
- Dependencies: only `linux/bitfield.h`; intended as the ABI-like internal contract between `stm32-dfsdm-core.c` and `stm32-dfsdm-adc.c`.
- Integration role: central hardware description layer. All programming sequences in the C files go through these macros, so mistakes here affect every mode.
- Risks: header has visible macro inconsistencies: `DFSDM_ISR_RCIP(v)` uses `DFSDM_ISR_RCIP` instead of `DFSDM_ISR_RCIP_MASK`, and `DFSDM_ICR_CLRSCDF_CH()` appears to call `DFSDM_ICR_CLRSCDF_MASK(y)` even though that macro is not parameterized. If either path is used later, it is a likely defect.
- Study notes: treat this as the hardware map. Pair it with the ADC/core files to understand which fields are actually exercised versus merely defined.
