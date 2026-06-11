# Research: sources/bpf-next/drivers/hwmon/aspeed-g6-pwm-tach.c

Source group: `group-001880-d718994f92b1`
Grouped report: `Docs/researches/groups/group-001880-d718994f92b1_research.md`

## `sources/bpf-next/drivers/hwmon/aspeed-g6-pwm-tach.c`
- Purpose: combined AST2600/AST2700 PWM framework driver plus hwmon fan-tach monitor for the newer Aspeed PWM/TACH IP block.
- Important symbols: PWM register model (`PWM_ASPEED_CTRL`, `PWM_ASPEED_DUTY_CYCLE`), tach register model (`TACH_ASPEED_CTRL`, `TACH_ASPEED_STS`), `aspeed_pwm_apply()`, `aspeed_pwm_get_state()`, and hwmon handlers around `aspeed_get_fan_tach_ch_rpm()`.
- Integration role: probe enables clock/reset, registers a 16-channel PWM chip via the generic PWM framework, parses DT child nodes with `tach-ch`, initializes tach channels, then registers a hwmon device exposing `fanX_input` and `fanX_div`.
- Dependencies: PWM subsystem, hwmon `with_info` API, platform clock/reset APIs, DT child-node parsing, direct MMIO.
- Study notes: PWM period is implemented with fixed maximum `DUTY_CYCLE_PERIOD` for better duty resolution; `duty_pt == 0` disables the PWM clock, and `duty_pt >= period+1` is normalized to “always active” by programming equal rise/fall points.
- Risks: `struct aspeed_pwm_tach_data` stores a single `tach_divisor` shared by all channels, but `fan_div` is exposed per channel and RPM conversion also uses that shared field, so per-channel divisor changes can affect other channels’ reported RPM math.
