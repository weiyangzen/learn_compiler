# Research: sources/bpf-next/drivers/thermal/renesas/rzg2l_thermal.c

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/renesas/rzg2l_thermal.c`
- Purpose: Renesas RZ/G2L TSU thermal driver that reads ADC-derived temperature codes, applies curvature correction and calibration, and exposes a single thermal zone.
- Important symbols/configuration: TSU registers `TSU_SM`, `TSU_ST`, `TSU_SAD`, `TSU_SS`; OTP trim registers `OTPTSUTRIM_REG(n)`; calibration fallbacks `SW_CALIB0_VAL`/`SW_CALIB1_VAL`; 8-sample averaging and curvature correction in `rzg2l_thermal_get_temp()`.
- Dependencies/integration: reset control, runtime PM, MMIO polling (`readl_poll_timeout`), thermal zone registration, and hwmon sysfs.
- Risks/study notes: this driver is read-only from the thermal framework perspective and does not implement trip programming; startup depends on conversion reaching `TSU_SS_CONV_RUNNING` within a short timeout; `pm_runtime_get_sync()` is not checked, so runtime-PM failures could be hidden until later access.
