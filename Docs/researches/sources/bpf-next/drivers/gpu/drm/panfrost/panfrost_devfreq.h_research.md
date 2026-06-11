# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_devfreq.h

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_devfreq.h`
- Purpose: Public state and API for Panfrost devfreq support.
- Important symbols/config: `struct panfrost_devfreq` stores devfreq handle, cooling handle, governor tuning, OPP-table presence, current/fast frequency, utilization timestamps, `busy_count`, and a spinlock.
- Dependencies/integration/risks/study: shared by device/job/driver code; `busy_count` is central to nested busy tracking and must stay balanced across submit, IRQ completion, suspend, and reset paths.
