# Research: sources/bpf-next/drivers/gpu/drm/radeon/sumo_dpm.c

Source group: `group-001798-459c34d4996e`
Grouped report: `Docs/researches/groups/group-001798-459c34d4996e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/sumo_dpm.c`
- Purpose: full DPM implementation for Sumo-family APUs, including BIOS parsing, register programming, power-state transitions, clock/power gating, thermal thresholds, and boost/SMU coordination.
- Important symbols: state accessors `sumo_get_ps`/`sumo_get_pi`; enable/disable flow `sumo_dpm_init`, `sumo_dpm_enable`, `sumo_dpm_set_power_state`, `sumo_dpm_disable`; BIOS parsers `sumo_parse_sys_info_table` and `sumo_parse_power_table`; programming helpers for BSP/AT/TP/voltage/dividers; boost handling via `BOOST_DPM_LEVEL`.
- Dependencies: uses Radeon core/MMIO helpers, ATOM BIOS tables, `r600_calculate_u_and_p`, clock-divider queries, UVD clock APIs, and SMU helpers from `sumo_smc.c`; register names come from `sumod.h`.
- Integration role: platform policy engine that translates ATOM PowerPlay and integrated-system-info tables into live DPM register state and SMU notifications.
- Risks: heavy reliance on BIOS table validity and magic defaults; several helpers silently return on failures such as divider lookup; boost uses special level `7` even though normal hardware levels are capped at 5, so code paths must treat it specially; many state transitions rely on polling without explicit timeout errors.
- Study notes: the main runtime path is `pre_set` -> optional dynamic patching -> `set_power_state` register reprogramming -> `post_set`; the data path is BIOS parse -> `sumo_power_info` population -> boot/ACPI/current/requested state snapshots.
