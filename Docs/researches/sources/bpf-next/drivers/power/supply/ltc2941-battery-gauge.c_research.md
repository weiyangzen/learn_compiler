# Research: sources/bpf-next/drivers/power/supply/ltc2941-battery-gauge.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/ltc2941-battery-gauge.c`
- Purpose: gas-gauge driver for LTC2941/2942/2943/2944, exposing charge counters, thresholds, voltage, current, and temperature with periodic change detection.
- Important symbols/config: `Qlsb` is computed from chip family, prescaler exponent, and `lltc,resistor-sense`; `ltc294x_reset()` programs monitor/scan mode and prescaler; writable properties are `CHARGE_FULL`, `CHARGE_EMPTY`, and `CHARGE_NOW`, implemented by temporarily shutting down the analog section when rewriting the accumulator.
- Dependencies/integration: raw I2C transfers/block writes, DT properties `lltc,resistor-sense` and optional `lltc,prescaler-exponent`, delayed work every `LTC294X_WORK_DELAY`, and family selection via I2C/OF IDs.
- Risks/study notes: the code comments allow negative sense resistance polarity, but the DT read path uses `of_property_read_u32()`, so encoding/sign expectations need care; several telemetry helpers keep computing values after a failed read and return the error only at the end; the work loop only notifies on raw charge-register changes.
