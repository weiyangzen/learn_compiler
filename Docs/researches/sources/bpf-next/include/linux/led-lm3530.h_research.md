# Research: sources/bpf-next/include/linux/led-lm3530.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/led-lm3530.h`
Platform-data header for the LM3530 backlight/LED driver. It enumerates current limits, ALS averaging times, brightness ramp timings, ALS resistor selections, operation modes (`MANUAL/ALS/PWM`), ALS input source modes, PWM callbacks, and `struct lm3530_platform_data`.

This is legacy board-data configuration rather than a generic class API. Risk is mostly misconfigured magic values: many fields are raw register encodings and only `PWM` mode should use `pwm_data`.
