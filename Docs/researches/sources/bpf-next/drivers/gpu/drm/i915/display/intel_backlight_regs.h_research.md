# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_backlight_regs.h

Source group: `group-001647-b91224bedd7e`
Grouped report: `Docs/researches/groups/group-001647-b91224bedd7e_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_backlight_regs.h`
- Purpose: MMIO definitions for backlight/PWM registers across legacy, PCH-split, VLV, and BXT/CNP-style hardware, plus utility pin control.
- Important symbols/configuration: legacy PWM control (`BLC_PWM_CTL`, `BLC_PWM_CTL2`, `BACKLIGHT_DUTY_CYCLE_MASK`), PCH CPU/PCH PWM regs, VLV per-pipe regs, BXT controller-specific `BXT_BLC_PWM_{CTL,FREQ,DUTY}`, and `UTIL_PIN_CTL` bits for controller 1 routing/polarity.
- Dependencies: register-definition helpers from `intel_display_reg_defs.h`.
- Integration role: consumed by `intel_backlight.c` to implement platform-specific setup, enable, disable, duty reads/writes, and polarity handling.
- Risks: naming is historically inconsistent (`CTL1` vs `CTL2`, CPU vs PCH), and semantics differ substantially across generations despite similar layouts.
- Study notes: useful to read alongside the per-platform setup/enable functions; each backend in `intel_backlight.c` maps almost one-to-one onto a subset of these macros.
