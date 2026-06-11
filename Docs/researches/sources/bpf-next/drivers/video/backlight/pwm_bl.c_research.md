# Research: sources/bpf-next/drivers/video/backlight/pwm_bl.c

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/backlight/pwm_bl.c`
Purpose: generic PWM-based backlight driver supporting platform data or DT, optional enable GPIO, optional regulator, and nonlinear brightness tables. `pwm_backlight_update_status()` is the core runtime path: compute duty cycle, apply PWM state, power the rail/GPIO on or off, and invoke optional board hooks.

Important symbols/config: `struct pwm_bl_data`, `compute_duty_cycle()`, `pwm_backlight_parse_dt()`, `pwm_backlight_brightness_default()`, and the CIE1931 helpers define how brightness levels are mapped. DT properties handled here include `brightness-levels`, `default-brightness-level`, `num-interpolated-steps`, `post-pwm-on-delay-ms`, and `pwm-off-delay-ms`.

Dependencies/integration role: integrates PWM, regulator, GPIO consumer APIs, the backlight class, and OF matching for `"pwm-backlight"`. Probe resolves the hardware resources, normalizes PWM state, derives `props.scale` from the table shape, registers a backlight device, and seeds initial power state using observed GPIO/regulator/PWM status.

Risks/study notes: `pwm_apply_might_sleep()` return values are ignored in `update_status()`, suspend, shutdown, and remove, so hardware-apply failures do not propagate. Initial-state sync assumes the optional enable GPIO path is safe to drive back into the observed state. Boards without regulator/GPIO intentionally keep PWM enabled at zero-duty to force an inactive output level, which is subtle and worth tracing when debugging “off but still on” behavior.
