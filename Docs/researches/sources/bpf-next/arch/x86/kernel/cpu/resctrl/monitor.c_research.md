# Research: sources/bpf-next/arch/x86/kernel/cpu/resctrl/monitor.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/monitor.c`
- Purpose: x86 monitoring path for L3 occupancy/MBM/ABMC plus Intel AET package telemetry passthrough.
- Important symbols: SNC handling via `logical_rmid_to_physical_rmid()`, low-level reads `__rmid_read_phys()` / `__cntr_id_read()`, reset/read entry points `resctrl_arch_rmid_read()`, `resctrl_arch_cntr_read()`, `rdt_get_l3_mon_config()`, ABMC enable/config helpers.
- Dependencies/integration: talks to `IA32_QM_*` and AMD ABMC MSRs, uses `arch_mbm_state` to turn raw counters into monotonic deltas, and updates resource metadata such as `mon_scale`, `num_rmid`, `mbm_cfg_mask`, `num_mbm_cntrs`.
- Risks/study notes: SNC mode is subtle because Linux uses logical RMIDs while hardware reads package/L3-scoped physical RMIDs; MBM overflow correction depends on discovered counter width and optional correction-factor tables; `-EINVAL` reads clear saved state to avoid bogus delta accumulation.
