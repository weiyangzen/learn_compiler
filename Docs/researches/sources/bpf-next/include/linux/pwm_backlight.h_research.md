# Research: sources/bpf-next/include/linux/pwm_backlight.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/pwm_backlight.h`
Purpose: platform data contract for the generic PWM backlight driver. Important fields in `struct platform_pwm_backlight_data` include brightness limits/defaults, period, optional level table, delays, and lifecycle/notification callbacks. Integration is board/platform configuration for `pwm_bl`; risk is that policy hooks (`notify`, `notify_after`, `init/exit`) are driver/board owned and can materially affect behavior.
