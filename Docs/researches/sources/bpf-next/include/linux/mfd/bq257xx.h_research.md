# Research: sources/bpf-next/include/linux/mfd/bq257xx.h

Source group: `group-003774-7007ae947668`
Grouped report: `Docs/researches/groups/group-003774-7007ae947668_research.md`

## `sources/bpf-next/include/linux/mfd/bq257xx.h`
- Purpose: lightweight register/bit header for TI BQ25703/BQ257xx charger devices plus shared device struct.
- Important symbols: register addresses for charge configuration, ADC, status, and options; scaling and range macros like `BQ25703_ICHG_STEP_UA`, `*_MIN_UV`, `*_MASK`; status/fault bits; ADC channel enable bits; `struct bq257xx_device`.
- Dependencies/integration: uses `i2c_client` and `regmap` through the device struct, but does not include the corresponding headers here, so users rely on transitive includes. Intended for charger/power-supply drivers layered on an MFD-style core.
- Risks: this file lacks an include guard, which is a concrete header hygiene bug and can produce duplicate-definition problems if included twice in one translation unit. All scaling constants are hardware ABI, so unit mistakes (`uA`/`uV`) would directly corrupt charge behavior.
- Study notes: the visible model is word-oriented register programming with masks plus engineering-unit conversion tables; start from the charge current/voltage and ADC sections.
