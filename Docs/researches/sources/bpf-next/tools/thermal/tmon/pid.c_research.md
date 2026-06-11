# Research: sources/bpf-next/tools/thermal/tmon/pid.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/tmon/pid.c`
- Purpose: PID controller implementation used by `tmon` for experimental cooling-device control.
- Important symbols: global `struct pid_params p_param`; cached inputs `xk_1`, `xk_2`; `init_thermal_controller()`, `controller_reset()`, `controller_handler()`.
- Dependencies: globals from `tmon.h` such as `ticktime`, `target_temp_user`, `LIMIT_HIGH/LOW`, and `set_ctrl_state()`.
- Integration role: control loop layer that converts temperature error into cooling-device state adjustments.
- Risks: apparent bug in sample history update: `xk_2 = xk_1` occurs after `xk_1 = xk`, so both become the current sample instead of shifting the previous sample. That weakens the derivative term. Gains are also hardcoded, not tuned.
- Study notes: the controller stops and resets when temperature is at least 3 degrees below target, reflecting a guard-band policy rather than continuous control.
