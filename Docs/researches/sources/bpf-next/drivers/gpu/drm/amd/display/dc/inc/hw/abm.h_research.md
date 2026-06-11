# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/abm.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/abm.h`
- Hardware abstraction for ABM/adaptive backlight management.
- `struct abm` carries `ctx`, function table, and `dmcu_is_running`; `abm_funcs` covers init, level changes, immediate disable, pipe binding, PWM backlight programming, pause, save/restore, and an extended `set_pipe_ex`.
- Integration/risk notes: linked from `resource_pool` and HW sequencer ABM steps. Risks are panel/OTG/power-sequence coupling and the fixed-point-ish `backlight_pwm_u16_16` contract, which callers must scale correctly.
