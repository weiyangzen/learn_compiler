# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_abm.c

Source group: `group-001389-47103085d896`
Grouped report: `Docs/researches/groups/group-001389-47103085d896_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_abm.c`
- Purpose: DCE-era ABM (adaptive backlight management) implementation, including direct register initialization and DMCU-mediated backlight/ABM commands.
- Important symbols: `dce_abm_set_pipe()` and `dce_abm_set_level()` send MCP commands through `MASTER_COMM_*`; `dmcu_set_backlight_level()` writes PWM level, frame ramp, and updates `BIOS_SCRATCH_2`; `dce_abm_init()` seeds sample rates, histogram settings, color coefficients, and min/max thresholds; `dce_abm_create()` / `dce_abm_destroy()` own object lifecycle.
- Dependencies: uses Linux allocation (`kzalloc_obj`, `kfree`), register helper macros, `dc.h`, `atom.h`, and the shared `struct abm` interface from `abm.h`.
- Integration role: bridges higher-level ABM/backlight calls to either direct register programming or DMCU mailbox commands, depending on `abm->dmcu_is_running`.
- Risks: many operations are silent no-ops when `dmcu_is_running == false`; `panel_inst` is ignored in `dce_abm_set_pipe()`; `controller_id == 0` forces `frame_ramp = 0`; timeouts are just `REG_WAIT` loops with no visible error propagation.
- Study notes: this is mostly message-sequencing code. Follow `dce_abm_set_backlight_level_pwm()` into `dmcu_set_backlight_level()` to understand the command protocol and scratch-register bookkeeping.
