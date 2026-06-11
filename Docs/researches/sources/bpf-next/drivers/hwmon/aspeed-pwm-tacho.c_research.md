# Research: sources/bpf-next/drivers/hwmon/aspeed-pwm-tacho.c

Source group: `group-001880-d718994f92b1`
Grouped report: `Docs/researches/groups/group-001880-d718994f92b1_research.md`

## `sources/bpf-next/drivers/hwmon/aspeed-pwm-tacho.c`
- Purpose: older AST2400/AST2500 Aspeed PWM + tach driver using regmap, manual hwmon sysfs groups, and optional thermal cooling devices from DT.
- Important symbols: large register/mask tables, `struct aspeed_pwm_tacho_data`, the `type_params[]` / `pwm_port_params[]` descriptor tables, and helpers such as `aspeed_set_pwm_port_fan_ctrl()` and `aspeed_get_fan_tach_ch_rpm()`.
- Integration role: probe maps registers, sets up regmap over MMIO, deasserts reset, enables the controller clock, creates one default PWM/tach “type” (`TYPEM`), parses each DT child fan node (`reg`, `aspeed,fan-tach-ch`, optional `cooling-levels`), and registers hwmon groups plus thermal cooling devices.
- Dependencies: regmap, platform clock/reset, hwmon sysfs groups, thermal OF cooling-device registration, DT-driven fan topology.
- Study notes: tach reads are serialized with `tach_lock` because all channels share `ASPEED_PTCR_RESULT`; fan RPM measurement is explicit trigger/poll/convert rather than interrupt-driven. PWM duty is stored as raw 0-255 “fan control” and mapped into rise/fall points using the configured PWM type period.
- Risks: only `TYPEM` is initialized in this file, so all PWM ports created here implicitly depend on that single timing profile; visibility of both PWM and fan attributes is entirely DT-driven, and tach timeout behavior depends on the computed measurement-period math.
