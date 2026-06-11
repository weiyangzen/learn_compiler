# Research: sources/bpf-next/drivers/iio/adc/88pm886-gpadc.c

Source group: `group-001924-83e469ee902f`
Grouped report: `Docs/researches/groups/group-001924-83e469ee902f_research.md`

## `sources/bpf-next/drivers/iio/adc/88pm886-gpadc.c`
- Purpose: GPADC IIO driver for the Marvell 88PM886 PMIC, exposing voltage, resistance, and internal temperature channels with runtime PM.
- Important symbols: `pm886_gpadc_channels[]` encodes channel type and per-channel LSB scaling in `address`; `gpadc_get_raw()` reads 12-bit big-endian samples; `gpadc_get_resistance_ohm()` enables GPADC biasing, searches for a usable bias current, and computes resistance from `uV/uA`.
- Configuration/modeling: voltage channels return raw + scale; temperature adds offset using `ABSOLUTE_ZERO_MILLICELSIUS`; GPADC0-3 are modeled as resistance channels using processed reads only; runtime PM powers the ADC block around reads and autosuspends after 50 ms.
- Dependencies/integration: depends on the `88pm886` MFD, dummy I2C device for the GPADC register page, regmap, IIO direct mode, and runtime PM.
- Risks: resistance measurement relies on heuristic voltage windows and warnings rather than a hardware status bit; `gpadc_set_bias()` uses `regmap_assign_bits()`, so correctness depends on that API’s semantics; cleanup after failures in resistance-path bias search is handled, but the final bias-disable ignores its own return value.
- Study notes: the key modeling trick is overloading `chan->address` as LSB size, which is later reused for both scale reporting and processed conversions.
