# Research: sources/bpf-next/drivers/iio/adc/at91-sama5d2_adc.c

Source group: `group-001930-088e23a9107a`
Grouped report: `Docs/researches/groups/group-001930-088e23a9107a_research.md`

## `sources/bpf-next/drivers/iio/adc/at91-sama5d2_adc.c`
Purpose: modern AT91/Microchip IIO ADC driver for `sama5d2` and `sama7g5`, covering direct reads, triggered buffers, optional DMA, touchscreen channels on SAMA5D2, and temperature sensing on SAMA7G5.

Important symbols/configuration:
- `struct at91_adc_reg_layout` abstracts per-SoC register maps; `sama5d2_layout` and `sama7g5_layout` are the core ABI split.
- `struct at91_adc_platform` describes channel tables, oversampling masks, trigger count, touch/temp support, and real bit width.
- Channel macros build IIO ABI: single-ended, differential, touch, pressure, and temp channels; note the preserved scan-index gap for SAMA5D2 differential ABI.
- DT / firmware properties consumed in probe: `atmel,min-sample-rate-hz`, `atmel,max-sample-rate-hz`, `atmel,startup-time-ms`, `atmel,trigger-edge-type`. Temperature calibration uses NVMEM cell `"temperature_calib"`.

Dependencies and integration:
- Heavy IIO integration: direct mode, triggered buffer, own trigger registration, sysfs FIFO watermark attrs, `fwnode_xlate`.
- Runtime PM, clocks, regulators, DMAengine, NVMEM, pinctrl, IRQs, and devicetree match data drive most behavior.
- Touch mode is implemented as a special buffered path using the ADC’s touchscreen engine, while normal scan buffers use either IRQ-driven reads or cyclic DMA.

Risks:
- Many mode interactions: direct conversion, hardware trigger, DMA, touchscreen, and temperature reconfiguration all share hardware state; locking and PM ordering are critical.
- `at91_adc_temp_sensor_configure()` temporarily overrides sample rate and oversampling globally; concurrent buffered activity would be problematic, so correctness depends on direct-mode exclusion.
- DMA timestamping is reconstructed from buffer progress rather than hardware timestamps, so timing accuracy depends on interrupt cadence and watermark behavior.
- There is SoC-specific errata handling around separate EOC registers; changing register write paths carelessly could break some parts.

Study notes:
- Good entry points: `at91_adc_probe()`, `at91_adc_hw_init()`, `at91_adc_buffer_prepare()`, `at91_adc_interrupt()`.
- The file is effectively two drivers behind one implementation: SAMA5D2 touchscreen-centric and SAMA7G5 temperature-sensor-centric.
- Oversampling handling is notable: hardware result width changes with OSR, then software left-shifts to match fixed IIO `realbits`.
