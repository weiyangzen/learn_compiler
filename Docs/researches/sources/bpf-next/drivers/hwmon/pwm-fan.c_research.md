# Research: sources/bpf-next/drivers/hwmon/pwm-fan.c

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/pwm-fan.c`
- Purpose: generic platform hwmon/thermal driver for PWM-controlled fans with optional tach inputs and regulator control.
- Important symbols: `struct pwm_fan_ctx` combines PWM state, tach IRQ sampling, thermal cooling levels, and optional stop-to-start kick parameters; `sample_timer()` converts pulse counts to RPM once per second; `enable_mode` controls how PWM and regulator behave when disabled.
- Dependencies/config: PWM, regulator, hwmon, thermal, platform properties (`cooling-levels`, `pulses-per-revolution`, `fan-stop-to-start-*`, `fan-shutdown-percent`).
- Integration role: probe acquires PWM/regulator, configures an initial duty cycle, registers hwmon channels dynamically based on tach IRQ count, and optionally registers a thermal cooling device.
- Risks/study notes: restart-from-stop behavior relies on temporary boost duty cycle and delay; property validation prevents impossible PWM values and zero PPR; cleanup restores either a shutdown PWM or fully disables hardware, which matters for system power-off semantics.
