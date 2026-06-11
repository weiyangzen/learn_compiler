# Research: sources/bpf-next/drivers/thermal/st/stm_thermal.c

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/st/stm_thermal.c`
- Purpose/integration: Independent STM32 DTS thermal driver that calibrates sensor timing from factory registers, converts measured periods to temperature, supports high/low trip IRQs, and registers one thermal zone plus hwmon.
- Key points/risks/study: Key flows are `stm_thermal_prepare()`, `stm_sensor_power_on/off()`, threshold conversion via `stm_thermal_calculate_threshold()`, and IRQ ack/re-enable in `stm_thermal_irq_handler()`; it uses register-derived `t0`, `fmt0`, and `ramp_coeff` rather than nvmem. Risks: threshold interrupt naming is inverted in `stm_enable_irq()` (`low_temp_enabled` enables `HIGH_THRESHOLD` and vice versa), and the factory `TS1_T0` decoding is binary-only (`30C` vs `130C`) from a masked field, so correctness depends on exact register encoding.
