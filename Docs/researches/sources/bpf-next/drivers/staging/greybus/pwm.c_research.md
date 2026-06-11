# Research: sources/bpf-next/drivers/staging/greybus/pwm.c

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/pwm.c`
- Purpose: PWM bridge driver exposing Greybus PWM channels as a Linux `pwm_chip`.
- Important symbols: `struct gb_pwm_chip`, Greybus operation helpers for activate/deactivate/config/polarity/enable/disable, `gb_pwm_get_npwm()`, and `gb_pwm_apply()` implementing modern atomic PWM state application.
- Configuration/protocol details: the protocol returns the highest valid PWM index, so `gb_pwm_get_npwm()` adds one; `gb_pwm_apply()` clamps 64-bit Linux period/duty values to 32-bit Greybus fields and disables the PWM before polarity changes when necessary.
- Dependencies/integration: gbphy runtime PM, Greybus PWM protocol, Linux PWM framework.
- Risks: PM reference lifetime is intentionally tied to enable/disable, so mismatched sequencing could leak or prematurely drop runtime PM; errors from disable during polarity transitions are ignored in some paths; 64-bit truncation to `U32_MAX` may materially change waveform requests without surfacing that fact to callers.
- Study notes: concise example of adapting modern `pwm_ops.apply` semantics onto a simpler remote protocol.
