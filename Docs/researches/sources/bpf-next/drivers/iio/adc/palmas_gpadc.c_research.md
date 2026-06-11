# Research: sources/bpf-next/drivers/iio/adc/palmas_gpadc.c

Source group: `group-001934-86df434ddee7`
Grouped report: `Docs/researches/groups/group-001934-86df434ddee7_research.md`

## `sources/bpf-next/drivers/iio/adc/palmas_gpadc.c`
- TI Palmas GPADC IIO driver providing direct reads plus threshold events via the PMIC AUTO conversion paths. It supports both raw ADC codes and per-channel “processed” values using trim-based calibration.
- Core state lives in `struct palmas_gpadc`; per-channel trim/calibration metadata lives in `struct palmas_gpadc_info`, populated by the static `palmas_gpadc_info[]` table and used by `palmas_gpadc_calibrate()` / `palmas_gpadc_get_calibrated_code()`.
- Runtime flow is `palmas_gpadc_read_prepare()` -> `palmas_gpadc_start_conversion()` -> `palmas_gpadc_read_done()`, with completion signaled by `palmas_gpadc_irq()`. Threshold events are configured through `event0`/`event1`, `palmas_adc_configure_events()`, and `palmas_gpadc_irq_auto()`.
- Device configuration comes from platform data or DT properties `ti,channel0-current-microamp`, `ti,channel3-current-microamp`, and `ti,enable-extended-delay`; probe also wires three IRQs and registers the IIO device.
- Integration depends on the Palmas MFD register helpers (`palmas_read/write/update_bits/bulk_read`) and IIO event infrastructure (`iio_push_event`, per-channel event specs).
- Risks/study notes: `palmas_gpadc_info[]` is static global data but its `gain/offset/gain_error` fields are mutated per device, so multiple instances would share calibration state. `palmas_gpadc_read_done()` runs even when the channel was already freerunning, which looks capable of stopping/masking AUTO conversions after a read. Probe calls `palmas_gpadc_calibrate()` but ignores failures.
