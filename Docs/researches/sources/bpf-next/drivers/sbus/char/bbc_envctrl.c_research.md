# Research: sources/bpf-next/drivers/sbus/char/bbc_envctrl.c

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/sbus/char/bbc_envctrl.c`
- Purpose: environmental control loop for UltraSPARC-III systems using BBC I2C temperature sensors and fan controllers.
- Important symbols: default `cpu_temp_limits`/`amb_temp_limits`, fan register constants, `set_fan_speeds()`, `get_current_temps()`, `analyze_*_temp()`, `kenvctrld()`, and attach/destroy helpers for temp/fan devices.
- Dependencies: BBC I2C transport (`bbc_i2c_*`), MAX1617 register definitions, platform device node names (`temperature`, `fan-control`), kernel thread/poweroff infrastructure.
- Integration role: consumer of the lower-level BBC I2C bus, implementing policy: sample sensors, log warnings, adjust fans, and force orderly shutdown before hardware cutoff.
- Risks: file explicitly warns that bad programming can power systems off; thresholds and fan-policy logic are global/static and assume at most two temp limit sets; linked global lists `all_temps`/`all_fans` are process-wide, not per-bus isolated in policy decisions.
- Study notes: `fan_todo` decisions are aggregated globally by `prioritize_fan_action()`, so one hot sensor can drive all fans to higher speed.
