# Research: sources/bpf-next/drivers/iio/adc/ab8500-gpadc.c

Source group: `group-001924-83e469ee902f`
Grouped report: `Docs/researches/groups/group-001924-83e469ee902f_research.md`

## `sources/bpf-next/drivers/iio/adc/ab8500-gpadc.c`
- Purpose: complex GPADC driver for the ST-Ericsson AB8500 family, exposing direct/raw and processed conversions for multiple PMIC-internal and external measurement channels, with runtime-PM-managed regulator power and interrupt-driven conversion completion.
- Important symbols: `struct ab8500_gpadc_chan_info` models per-channel ADC mode, averaging, trigger edge, and timer; `ab8500_gpadc_read()` programs the conversion, waits on `completion`, and reads single or double results; `ab8500_gpadc_read_calibration_data()` parses OTP calibration words into gain/offset tables.
- Configuration/modeling: channels are discovered from firmware child nodes, not statically compiled; processed values are returned in millivolts/milliamps/millicelsius depending on channel type. Some channels support hardware-triggered conversions, and combined channels can yield secondary `ibat` data.
- Dependencies/integration: relies on the ABX500/AB8500 MFD register APIs, interrupt names from the platform device, a `vddadc` regulator, runtime PM, and IIO `fwnode_xlate` for consumer references.
- Risks: large amount of device-family-specific calibration math and OTP bit unpacking makes maintenance error-prone; conversion code has many ASIC-version branches and special cases; some fallback behavior uses interpolation when calibration is unavailable, changing precision; `pm_runtime_get_sync()` return value is not checked.
- Study notes: understand this file in three layers: firmware channel parsing, conversion sequencing, and OTP-based processed-value calibration. The OTP decoding comments are essential documentation.
