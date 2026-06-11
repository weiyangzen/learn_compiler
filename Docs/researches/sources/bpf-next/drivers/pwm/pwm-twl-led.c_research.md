# Research: sources/bpf-next/drivers/pwm/pwm-twl-led.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-twl-led.c`
- Purpose: TWL4030/TWL6030 LED-PWM driver, distinct from the generic TWL PWM block and specialized to the PMIC’s LED outputs.
- Key pieces: TWL4030 path programs two-byte LED PWM sequences with fixed minimum on-time and awkward off-time encoding; TWL6030 path writes a simple 8-bit on-time and mode bits in `LED_PWM_CTRL{1,2}`.
- Behavior/integration: device type decides `npwm` and `pwm_ops`; `apply()` always reconfigures before enabling because disabled-state shortcuts may leave software state ahead of hardware; TWL6030 `request/free` switch the LED mode between OFF and HW ownership.
- Risks/study notes: no `get_state()`, only relative duty is implemented, and `duty_cycle=0` still produces one active tick, so consumers should prefer disabling for fully off behavior.
