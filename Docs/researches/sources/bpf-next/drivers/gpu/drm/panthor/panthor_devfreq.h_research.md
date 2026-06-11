# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_devfreq.h

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_devfreq.h`
- Purpose: declares the Panthor devfreq API.
- Important symbols: init, suspend/resume, busy/idle accounting, and frequency query entry points; forward-declares `struct panthor_devfreq`.
- Integration role: consumed by device bring-up, PM paths, scheduler/usage tracking, and fdinfo reporting.
- Study notes: API is intentionally narrow; the implementation owns policy and internal accounting state.
