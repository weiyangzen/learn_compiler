# Research: sources/bpf-next/drivers/iio/adc/max77541-adc.c

Source group: `group-001932-b7232659a93f`
Grouped report: `Docs/researches/groups/group-001932-b7232659a93f_research.md`

## `sources/bpf-next/drivers/iio/adc/max77541-adc.c`
- Purpose: platform IIO child driver exposing ADC channels from the MAX77541 PMIC via the parent MFD regmap.
- Important symbols/config: channel enum distinguishes `VSYS`, `VOUT1`, `VOUT2`, and `TEMP`; `max77541_adc_scale()` derives VOUT scale from `MAX77541_REG_M2_CFG1` range bits, while temperature uses fixed `1725` scale and an offset based on absolute zero.
- Dependencies: platform device under `mfd/max77541`, parent regmap from `dev_get_regmap()`, direct-mode IIO only.
- Integration role: `probe()` allocates a small IIO device whose private data is just a `struct regmap *`, binds fixed channel descriptors, and registers the device.
- Risks: VOUT1/VOUT2 both read `MAX77541_REG_M2_CFG1`, so behavior assumes a shared range config; no null-check on parent regmap; only raw/scale/offset are provided, with no buffering or event support.
- Study notes: this is a straightforward MFD child pattern; nearly all device-specific meaning lives in scale decoding rather than transport code.
