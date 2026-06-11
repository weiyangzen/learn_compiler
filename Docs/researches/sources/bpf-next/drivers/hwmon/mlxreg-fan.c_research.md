# Research: sources/bpf-next/drivers/hwmon/mlxreg-fan.c

Source group: `group-001890-5bd1d7a72252`
Grouped report: `Docs/researches/groups/group-001890-5bd1d7a72252_research.md`

## `sources/bpf-next/drivers/hwmon/mlxreg-fan.c`
Purpose: platform hwmon and thermal-cooling driver for Mellanox/NVIDIA modular fan platforms, abstracting up to 24 tachometers and 4 PWMs over a parent regmap described by `mlxreg_core_platform_data`. Important structures are `mlxreg_fan_tacho`, `mlxreg_fan_pwm`, and `mlxreg_fan`; configuration is discovered by parsing labeled pdata entries (`"tacho"`, `"pwm"`, `"conf"`) in `mlxreg_fan_config()`, while RPM conversion uses programmable sample/divider parameters and optional presence registers/capability registers. Integration registers hwmon unconditionally and thermal cooling devices when enabled, with arbitration between hwmon PWM requests and thermal minimum states via `last_hwmon_state`/`last_thermal_state`. Risks/study notes: correctness depends heavily on external pdata labels and capability register semantics; PWM writes are clamped to 20-100% duty; presence handling is drawer-oriented and maps multiple tachos onto shared presence bits.
