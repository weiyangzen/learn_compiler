# Research: sources/bpf-next/drivers/macintosh/windfarm_pm81.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_pm81.c`
- Purpose: iMac G5 (`PowerMac8,1`/`8,2`) thermal logic with one system-fan loop and one CPU-fan loop using model-specific scaling tables.
- Key symbols: `wf_smu_create_sys_fans()`, `wf_smu_sys_fans_tick()`, `wf_smu_create_cpu_fans()`, `wf_smu_cpu_fans_tick()`, and the config table `wf_smu_sys_all_params`.
- Dependencies/integration: depends on SMU sensor/control modules and generic PID helpers. Uses Windfarm notifier events and clamps CPU frequency on failure/overtemp.
- Risks/study notes: remove path documents known races explicitly and uses `msleep(1000)` as a crude barrier before `wf_put_*()` cleanup. Model-dependent presence of `fan_hd` is handled, but most naming assumptions are still string-based. Overtemp is surfaced through core `wf_set_overtemp()/wf_clear_overtemp()`.
