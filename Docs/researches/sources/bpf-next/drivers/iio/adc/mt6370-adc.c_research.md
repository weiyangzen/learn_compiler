# Research: sources/bpf-next/drivers/iio/adc/mt6370-adc.c

Source group: `group-001933-dfc0ba2c5fd2`
Grouped report: `Docs/researches/groups/group-001933-dfc0ba2c5fd2_research.md`

## `sources/bpf-next/drivers/iio/adc/mt6370-adc.c`
- Purpose: MT6370/RT5081-family charger ADC driver providing raw, scale, and temperature offset data through IIO.
- Important symbols/config: `mt6370_adc_read_channel()` starts conversion by writing `MT6370_REG_CHG_ADC`, polls for `MT6370_ADC_START_MASK` clear, then reads big-endian result from `MT6370_REG_ADC_DATA_H`; scale selection depends on channel plus runtime charger settings in `CHG_CTRL3`/`CHG_CTRL7`; vendor ID from `MT6370_REG_DEV_INFO` selects IBUS/IBAT scaling variants.
- Dependencies: `regmap`, IIO core, dt-binding channel IDs from `mediatek,mt6370_adc.h`, parent platform regmap.
- Integration role: lightweight platform IIO device on top of a charger/MFD parent, exposing nine channels with stable labels.
- Risks/study notes: `mt6370_adc_read_offset()` ignores `chan` and always returns `-20`, but only `TEMP_JC` advertises offset support, so correctness relies on channel metadata; ADC accesses are serialized by `adc_lock`; scale math mixes integer and fractional returns, so channel consumers need per-channel interpretation.
