# Research: sources/bpf-next/drivers/pwm/pwm-max7360.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-max7360.c`
- Purpose: PWM subdriver for the MAX7360 MFD, using the newer waveform-oriented PWM core callbacks.
- Important symbols/config: fixed period `2 ms`; `struct max7360_pwm_waveform` stores `duty_steps` and `enabled`; `round_waveform_tohw()/fromhw()` translate between generic waveform API and 8-bit hardware duty plus GPIO-enable bit.
- Dependencies/integration: parent `regmap` from `max7360` MFD, reused parent OF node via `device_set_of_node_from_dev()`, asynchronous platform probe.
- Risks/study notes: only normal polarity and duty changes are supported; disabling puts the output Hi-Z immediately; this is a good example of the kernel’s waveform-based PWM API rather than the older state API.
