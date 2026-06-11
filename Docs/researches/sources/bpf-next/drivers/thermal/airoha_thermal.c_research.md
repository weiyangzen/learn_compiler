# Research: sources/bpf-next/drivers/thermal/airoha_thermal.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/airoha_thermal.c`
- Purpose: Airoha EN7581 thermal driver that reads an ADC-backed diode sensor, translates raw values into temperatures, programs monitor thresholds, and handles threshold interrupts.
- Important symbols: large EN7581 register map, conversion macros `TEMP_TO_RAW` / `RAW_TO_TEMP`, `struct airoha_thermal_priv`, `airoha_thermal_get_temp()`, `airoha_thermal_set_trips()`, `airoha_thermal_irq()`, setup helpers for ADC calibration and monitor programming.
- Dependencies/integration: uses a syscon regmap for SCU-side ADC muxing plus MMIO for thermal-monitor registers; registers as an OF thermal-zone sensor and triggers thermal core updates from IRQs.
- Risks/study notes: two suspicious code points are visible: `airoha_thermal_set_trips()` clamps `low` using `high` as input, and `airoha_thermal_setup_monitor()` writes `EN7581_FILT_INTERVAL` twice where the second field appears intended for `EN7581_SEN_INTERVAL`; calibration falls back to an uncalibrated mode if EFUSE data is absent.
