# Research: sources/bpf-next/drivers/pwm/pwm-gpio.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-gpio.c`
- Purpose: pure software PWM over one GPIO using an `hrtimer`; exposes a single atomic PWM channel.
- Important symbols/config: `struct pwm_gpio` holds current/next `pwm_state`, `running/changing/level`, and a spinlock; `pwm_gpio_round()` snaps period/duty down to `hrtimer_resolution`; `pwm_gpio_timer()` applies deferred updates only at period boundaries.
- Dependencies/integration: uses non-sleeping GPIOs only (`gpiod_cansleep()` rejected), `hrtimer`, firmware node GPIO lookup, and `pwm_chip.atomic = true`.
- Risks/study notes: very short pulses below timer resolution are rejected; state changes while running are intentionally delayed until the output goes low; CPU/timer jitter is inherent because this is not hardware PWM.
