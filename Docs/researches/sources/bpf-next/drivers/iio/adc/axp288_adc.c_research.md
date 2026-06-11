# Research: sources/bpf-next/drivers/iio/adc/axp288_adc.c

Source group: `group-001930-088e23a9107a`
Grouped report: `Docs/researches/groups/group-001930-088e23a9107a_research.md`

## `sources/bpf-next/drivers/iio/adc/axp288_adc.c`
Purpose: minimal AXP288 PMIC ADC driver for direct raw reads, with special handling for the shared TS/GPADC current source and platform quirks around TS bias.

Important symbols/configuration:
- `AXP288_ADC_EN_MASK` enables all ADCs except TS by default to avoid disturbing charger/fuel-gauge behavior.
- `struct axp288_adc_info` stores `regmap`, a mutex, and `ts_enabled` state.
- `axp288_adc_set_ts()` temporarily switches TS current-source mode to `ONDEMAND` for `AXP288_GP_ADC_H`, then restores it; this is the core hardware workaround.
- DMI quirk table `axp288_adc_ts_bias_override` force-programs TS bias current for specific broken-firmware systems.

Dependencies and integration:
- Uses parent `axp20x_dev` regmap from the AXP MFD.
- Registers IIO maps for battery, PMIC temp, GPADC/system temp, and charge-current consumers.
- Exposes only raw reads; no scale/offset callbacks are provided here.

Risks:
- GPADC correctness depends on correct TS-current switching and settling delay; failures only log generic errors.
- ADC stays enabled even during suspend by design to preserve internal fuel-gauge functionality, so this driver intentionally prioritizes PMIC behavior over aggressive power saving.
- Only raw values are exported, leaving conversion responsibility to consumers or higher layers.

Study notes:
- Small file; focus on `axp288_adc_initialize()` and `axp288_adc_set_ts()` to understand the hardware-sharing constraint.
- The DMI override list is part of functional correctness, not just cosmetic platform quirk handling.
