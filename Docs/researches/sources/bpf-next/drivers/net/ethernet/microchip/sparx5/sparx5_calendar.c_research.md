# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_calendar.c

Source group: `group-002592-521b2b087bae`
Grouped report: `Docs/researches/groups/group-002592-521b2b087bae_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_calendar.c`
Purpose: generic Sparx5/LAN969x calendar subsystem for QSYS auto-calendar and DSM per-taxi schedules, plus programming and validation. Important symbols: `sparx5_target_bandwidth()` and `sparx5_clk_to_bandwidth()` enforce platform/core limits; `sparx5_get_port_cal_speed()` converts active port configs into calendar bandwidth classes; `sparx5_dsm_calendar_calc()` is the generic scheduler; `sparx5_dsm_calendar_check()` validates slot spacing; `sparx5_dsm_calendar_update()` writes hardware calendars. Dependencies/integration: calls the platform `ops->dsm_calendar_calc`, so LAN969x can override only the calculation step while reusing validation/programming; depends heavily on `sparx5->data->consts` and many DSM/QSYS/HSCH registers. Risks/study notes: several bandwidth and spacing rules are encoded as magic constants (`SPX5_DSM_CAL_BW_LOSS`, grant rate `671`, slot separation heuristics); failure paths are explicit, so this is a good file for studying platform resource constraints.
