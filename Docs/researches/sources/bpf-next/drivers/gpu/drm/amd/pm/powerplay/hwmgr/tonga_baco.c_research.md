# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/tonga_baco.c

Source group: `group-001587-d09dd505d329`
Grouped report: `Docs/researches/groups/group-001587-d09dd505d329_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/tonga_baco.c`
- Purpose: hard-coded BACO entry/exit sequencing for Tonga-family SMU7-era GPUs, including Topaz/Iceland-specific variants.
- Important symbols/config: static `baco_cmd_entry` tables (`gpio_tbl`, `enable_fb_req_rej_tbl`, `use_bclk_tbl`, `turn_off_plls_tbl`, `enter_baco_tbl`, `exit_baco_tbl`, cleanup tables) encode direct register writes, read-modify-writes, waits, and delays.
- Key logic: `tonga_baco_set_state()` checks current BACO state via `smu7_baco_get_state()`, skips no-op transitions, then executes different command-table sequences for entering or exiting BACO; Topaz gets reduced GPIO/cleanup tables and an explicit `20ms` exit delay.
- Dependencies/integration: depends on register definition headers from GMC/BIF/DCE/SMU blocks plus external helpers `baco_program_registers()` and `smu7_baco_get_state()`.
- Risks/study notes: the control flow is easy to misread because `baco_program_registers()` return semantics are not obvious from this subset, yet they directly drive whether the function returns `0` or falls through to `-EINVAL`; these tables are pure hardware scripts, so any edit needs register-spec validation rather than normal software reasoning.
