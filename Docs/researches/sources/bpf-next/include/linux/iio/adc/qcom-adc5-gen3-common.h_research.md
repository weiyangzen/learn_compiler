# Research: sources/bpf-next/include/linux/iio/adc/qcom-adc5-gen3-common.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/adc/qcom-adc5-gen3-common.h`
- Purpose: common register map, channel metadata, and helper APIs for Qualcomm PMIC ADC5 Gen3 main/auxiliary ADCs and associated thermal monitor devices.
- Important symbols: many register offsets/bitfields (`ADC5_GEN3_*`), virtual-channel composition macros, channel IDs, enums for calibration and timing, `struct adc5_sdam_data`, `struct adc5_device_data`, `struct adc5_channel_common_prop`, `struct tm5_aux_dev_wrapper`, and read/write/scale/helper function declarations.
- Dependencies/integration: depends on auxiliary bus, regmap, bitfield helpers, generic Qualcomm VADC scaling (`qcom-vadc-common.h`), and device-level mutex helpers. The `tm5_aux_dev_wrapper` shows explicit split between ADC core and thermal-monitor auxiliary devices.
- Risks: SDAM index/base addressing and virtual SID/channel packing are easy to misuse. Register bit definitions encode both measurement control and interrupt clearing; wrong writes can wedge conversions or events.
- Study notes: separate three layers: raw register protocol, per-channel property metadata, and scaling/thermal conversion helpers.
