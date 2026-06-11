# Research: sources/bpf-next/drivers/iio/adc/mp2629_adc.c

Source group: `group-001933-dfc0ba2c5fd2`
Grouped report: `Docs/researches/groups/group-001933-dfc0ba2c5fd2_research.md`

## `sources/bpf-next/drivers/iio/adc/mp2629_adc.c`
- Purpose: simple IIO ADC frontend for the MP2629 charger PMIC, exposing five one-shot/direct channels backed by the parent MFD regmap.
- Important symbols/config: `MP2629_ADC_CHAN()` and `mp2629_channels[]` define `BATT_VOLT`, `SYSTEM_VOLT`, `INPUT_VOLT`, `BATT_CURRENT`, `INPUT_CURRENT`; `mp2629_read_raw()` returns raw register values plus fixed per-channel scale; probe enables ADC via `MP2629_REG_ADC_CTRL` bits `MP2629_ADC_START` and `MP2629_ADC_CONTINUOUS`.
- Dependencies: Linux IIO core, `regmap`, platform driver model, and parent `struct mp2629_data` from `<linux/mfd/mp2629.h>`; uses IIO consumer mapping through `mp2629_adc_maps[]`.
- Integration role: child platform device under the MP2629 MFD; registers an IIO device named `"mp2629-adc"` and publishes named maps for `"mp2629_charger"` consumers.
- Risks/study notes: only `INPUT_VOLT` masks off bit 7 in raw reads, implying mixed register layout; cleanup disables `CONTINUOUS` then `START`, but probe failure path clears them in two separate writes as well; no buffered mode, no locking, and scales are hardcoded from datasheet assumptions.
