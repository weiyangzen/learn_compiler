# Research: sources/bpf-next/drivers/thermal/gov_fair_share.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/gov_fair_share.c`
- Purpose: allocates cooling states proportionally across instances by trip level and instance weight.
- Key symbols: `get_trip_level()` counts crossed trips and traces the highest one; `fair_share_throttle()` computes `target = trip_level * cdev->max_state * weight / divisor`.
- Dependencies/integration: thermal core trip descriptors and instance weights; updates cdevs through `thermal_cdev_update_nocheck()`.
- Risks/study notes: uses `tz->num_trips` as the denominator, so inactive/critical/hot trips still affect scaling; if all weights are zero, it falls back to equal sharing by instance count.
