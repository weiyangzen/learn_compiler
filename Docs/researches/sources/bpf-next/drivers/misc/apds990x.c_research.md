# Research: sources/bpf-next/drivers/misc/apds990x.c

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/apds990x.c`
Purpose: combined ambient-light/proximity sensor driver with IRQ-driven measurement updates, runtime PM, regulator control, and extensive sysfs tuning.
Important symbols: `struct apds990x_chip` stores calibration, thresholds, gains, regulators, and cached measurements; `apds990x_irq()` is the measurement/threshold update engine; `apds990x_get_lux()` and `apds990x_calc_again()` implement lux conversion and automatic gain control.
Dependencies: I2C SMBus, regulators, IRQs, runtime PM, wait queues, and platform data `struct apds990x_platform_data`.
Integration role: full-featured sensor driver exposing custom sysfs controls for lux/proximity readings, thresholds, rates, and power state.
Risks: many I2C writes ignore return codes during configure/refresh paths; platform data is mandatory, so DT/ACPI-less integration is assumed; sensor behavior depends heavily on calibration constants and IRQ availability.
Study notes: ALS readings are interrupt-driven and `lux0_input` waits for a fresh result; threshold calculations reverse-map user lux thresholds into clear-channel ADC thresholds using the last IR/clear ratio and next gain.
