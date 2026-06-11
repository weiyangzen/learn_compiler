# Research: sources/bpf-next/drivers/pwm/pwm-twl.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-twl.c`
- Purpose: generic TWL4030/TWL6030 PWM driver for the PMIC PWMs, separate from the LED-oriented driver above.
- Key pieces: shared `twl_pwm_config()` writes the odd two-byte on/off encoding; TWL4030 path also manages pin muxing through `PMBR1`, preserving prior mux bits in `twl4030_pwm_mux`; TWL6030 path manipulates cached `TOGGLE3` bits with a mutex.
- Behavior/integration: `apply()` variants are straightforward enable/config/disable wrappers; TWL4030 `request/free` switch GPIO pins into and out of PWM mode, while TWL6030 has no explicit request hook.
- Risks/study notes: same hardware limitation as LED mode applies to duty encoding; no `get_state()`, and enable/disable are mediated over I2C register transactions rather than local MMIO.
