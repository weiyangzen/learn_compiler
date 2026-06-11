# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/power/power_helpers.h

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/power/power_helpers.h`
- Purpose: public declarations for the power helper routines and ABM parameter input struct.
- Important symbols: `dmcu_iram_parameters`, `dmcu_load_iram`, `dmub_init_abm_config`, Replay/PSR helpers, `fill_custom_backlight_caps`, `reset_replay_dsync_error_count`.
- Dependencies: includes DMCU/ABM/core display headers and forward-declares `resource_pool`.
- Integration role: defines the callable surface used by display power-management code around ABM, PSR, and Replay.
- Risks/study notes: header declares `change_replay_to_psr` and `change_psr_to_replay`, but implementations are not visible in this subset, so call sites should be checked elsewhere before assuming local definitions.
