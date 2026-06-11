# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_tas.c

Source group: `group-002377-e4315d631945`
Grouped report: `Docs/researches/groups/group-002377-e4315d631945_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_tas.c`
- Purpose: implements Time-Aware Shaper/TAPRIO offload for SJA1105 by translating per-port TAPRIO schedules and tc-gate-derived VL gating into static schedule tables, then keeping the hardware scheduler synchronized with the PTP clock.
- Important symbols: `sja1105_init_scheduling()` rebuilds `BLK_IDX_SCHEDULE*` tables; `sja1105_tas_set_runtime_params()` derives shared runtime timing; `sja1105_tas_check_conflicts()` detects coincident gate events; `sja1105_setup_tc_taprio()` is the DSA entrypoint; `sja1105_tas_state_machine()` handles start/stop/restart after PTP adjustments.
- Dependencies/integration: depends on `sja1105_static_config.c` tables/packing, PTP helpers (`sja1105_ptp_commit`, `__sja1105_ptp_gettimex`), TAPRIO offload structs, workqueues, and `sja1105_static_config_reload()` to push rebuilt scheduling config.
- Risks: schedule rebuild is wholesale and allocation-heavy; conflict detection is brute-force over entries/occurrences; all intervals and base times are quantized to 200 ns deltas and zero-length deltas are rejected. The code explicitly does not support TAPRIO cycle-time extension.
- Study notes: the core model is “global linear schedule table + up to 8 subschedules.” The long comment block is worth studying; it explains the otherwise non-obvious mapping between Linux gate schedules and SJA1105 hardware tables.
