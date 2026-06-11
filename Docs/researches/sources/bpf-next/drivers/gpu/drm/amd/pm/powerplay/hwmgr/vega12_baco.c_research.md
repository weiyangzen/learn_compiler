# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_baco.c

Source group: `group-001589-50cdaaf19ff7`
Grouped report: `Docs/researches/groups/group-001589-50cdaaf19ff7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_baco.c`
- Purpose: Vega12 BACO entry/exit sequencing. It programs register-command tables to move the GPU into or out of BACO low-power state.
- Important symbols/configuration: four `static const struct soc15_baco_cmd_entry` tables define the sequence: `pre_baco_tbl`, `enter_baco_tbl`, `exit_baco_tbl`, and `clean_baco_tbl`. `vega12_baco_set_state()` is the single exported control function.
- Control flow: the function queries current state with `smu9_baco_get_state()`, skips if already in target state, then for BACO-in tries a hardware pre-sequence, sends `PPSMC_MSG_EnterBaco`, and programs the enter table. For BACO-out it enforces a 20 ms delay before programming exit and cleanup tables.
- Dependencies/integration: depends on SOC15 BACO helpers (`soc15_baco_program_registers`), SMU BACO state helpers (`smu9_baco_get_state`), Vega12 register headers, and `PPSMC_MSG_EnterBaco`.
- Risks: the success/error logic is non-obvious because it treats a nonzero return from `soc15_baco_program_registers()` as the condition to continue into fallback/next steps, then often returns `0` from inside those branches. That makes the intended meaning of helper return codes important. The table-driven sequencing is hardware-sensitive and packed with magic register fields.
- Study notes: this file is a concise example of AMD’s command-table style for power-state transitions: the policy is tiny because the hardware script is encoded in static arrays.
