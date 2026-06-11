# Research: sources/bpf-next/drivers/hwmon/axi-fan-control.c

Source group: `group-001881-f6a301f7312c`
Grouped report: `Docs/researches/groups/group-001881-f6a301f7312c_research.md`

## `sources/bpf-next/drivers/hwmon/axi-fan-control.c`
- Purpose: Platform hwmon driver for Analog Devices’ AXI fan-control HDL core, exposing fan RPM, PWM duty, temperature, and programmable thermal thresholds backed by MMIO registers and IRQs.
- Important symbols/config: register map macros (`ADI_REG_*`), helpers for PWM/RPM/temperature conversion, threaded IRQ handler tracking `hw_pwm_req`, `update_tacho_params`, and `fan_fault`, plus extra sysfs threshold attributes built with `SENSOR_DEVICE_ATTR_RW`.
- Integration/risk/study notes: depends on MMIO resource mapping, enabled clock, DT property `pulses-per-revolution`, version matching via `adi-axi-common.h`, and hwmon notification on hardware-driven PWM changes. Risks are trusting hardware invariants like nonzero `PWM_PERIOD`, stateful IRQ sequencing for tach recalibration, and raw register writes with little validation of threshold ranges.
