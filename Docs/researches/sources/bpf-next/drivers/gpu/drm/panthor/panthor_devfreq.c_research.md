# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_devfreq.c

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_devfreq.c`
- Purpose: implements GPU DVFS integration through Linux devfreq and OPP.
- Important symbols: `struct panthor_devfreq` stores devfreq handle, simple-ondemand governor data, busy/idle accounting, and a spinlock; `panthor_devfreq_get_dev_status()` samples utilization and resets counters each polling window; `panthor_devfreq_init()` wires OPP tables, optional SRAM regulator, initial OPP selection, fastest rate discovery, governor thresholds, and optional thermal cooling registration.
- Dependencies/integration: uses clock rate from `ptdev->clks.core`, runtime busy/idle notifications from `panthor_devfreq_record_busy/idle()`, devm OPP/regulator helpers, and exposes current frequency for fdinfo.
- Risks/study notes: utilization percentage debug print divides by `status->total_time / 100`, so zero/very small windows deserve scrutiny; regulator handling intentionally keeps supplies enabled for device lifetime; if no devfreq device is created, all record/get helpers become silent no-ops.
