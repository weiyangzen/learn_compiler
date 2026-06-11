# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x_calendar.c

Source group: `group-002592-521b2b087bae`
Grouped report: `Docs/researches/groups/group-002592-521b2b087bae_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x_calendar.c`
Purpose: LAN969x-specific DSM taxi calendar generator, simpler than the generic Sparx5 implementation. Important symbols: `lan969x_taxi_ports` defines 5 taxis with up to 10 device slots each; `lan969x_dsm_cal_get_dev()` buckets active ports by bandwidth class; `lan969x_dsm_calendar_calc()` sizes the calendar, computes per-speed slot counts/gaps, and fills `data->schedule`. Dependencies/integration: called through `lan969x_ops.dsm_calendar_calc`, uses generic helpers like `sparx5_clk_period()`, `sparx5_get_port_cal_speed()`, and `sparx5_cal_speed_to_value()`. Risks/study notes: schedule placement is greedy and order-sensitive; it validates aggregate bandwidth but not the deeper spacing constraints checked later by generic `sparx5_dsm_calendar_check()`.
