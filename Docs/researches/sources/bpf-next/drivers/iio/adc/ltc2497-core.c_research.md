# Research: sources/bpf-next/drivers/iio/adc/ltc2497-core.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/ltc2497-core.c`
- Purpose: shared core for LTC2496/LTC2497-family parts, handling conversion timing, common channel tables, scale, regulator management, and IIO registration.
- Key symbols/config: `ltc2497core_wait_conv()` distinguishes “conversion still running”, “automatic mode data still valid”, and “need to trigger new measure”; `ltc2497core_read()` hides the two-phase “program address then later read result” protocol; common channel table exposes 16 single-ended plus 16 differential combinations.
- Integration/deps: exported namespace symbols `ltc2497core_probe/remove` are consumed by both SPI and I2C wrappers; requires a `vref` regulator and optional platform IIO maps.
- Risks/study notes: core state tracks only one previous address/time, so access is serialized by a mutex and assumes a single conversion context; channel address encoding packs single-ended/differential/sign bits into `.address`, which is central to wrapper correctness.
