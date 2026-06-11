# Research: sources/bpf-next/drivers/devfreq/event/exynos-ppmu.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/event/exynos-ppmu.c`
- Exynos PPMU backend: creates multiple `devfreq_event_dev` instances per DT `events` child node, supporting both legacy PPMU and PPMU v2 register layouts.
- Important symbols: event-name lookup is driven by the static `ppmu_events[]` table and `exynos_ppmu_find_ppmu_id()`; v1/v2 op tables implement `disable`, `set_event`, `get_event`; `of_get_devfreq_events()` builds per-event descriptors from DT `event-name` and optional `event-data-type`, otherwise installs sensible RO/WO data-count defaults.
- Integration/risk notes: multiple logical events share one regmap/hardware block, so concurrent consumers can interfere through shared enable/reset state; unsupported DT child names are warned and skipped, reducing `j` below `num_events`; counter width handling differs for channel 3 between v1 and v2 and is a likely portability bug surface.
