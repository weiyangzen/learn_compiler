# Research: sources/bpf-next/drivers/input/misc/max77693-haptic.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/max77693-haptic.c`
- Purpose: Force-feedback haptic driver for MAX77693/MAX77705/MAX77843, driving either external PWM-controlled vibration or internal paths with regulator and PMIC register programming.
- Important symbols/config: Variant enum `enum max77693_types`, state in `struct max77693_haptic`, device-specific config write path `max77693_haptic_configure()`, optional MAX77843 bias control, and memless FF callback `max77693_haptic_play_effect()`.
- Dependencies: PMIC regmaps from parent MFD, PWM framework, regulator framework, input FF memless API, workqueues, PM sleep ops.
- Integration role: `probe()` selects the correct regmap/register layout per PMIC variant, acquires PWM/regulator, creates an FF-capable input device, and registers it. Open enables bias/regulator; rumble requests schedule work that updates PWM duty and PMIC enable bits; suspend/resume mirror the enabled state.
- Risks: Enable/disable sequencing spans PWM, PMIC config, low-system settings, and optional bias; failures in the middle rely on partial rollback. Duty-cycle math uses `state.period + pwm_duty` divided by 2, so the configured PWM duty is centered around 50%, which is specific to this hardware’s expected waveform.
- Study notes: Treat this as a state machine around `enabled`, `magnitude`, and `pwm_duty`. Variant differences are mostly register addresses/bit layouts, not behavioral redesign.
