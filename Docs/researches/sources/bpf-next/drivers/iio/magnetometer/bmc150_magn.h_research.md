# Research: sources/bpf-next/drivers/iio/magnetometer/bmc150_magn.h

Source group: `group-001957-693a5d6d5ddf`
Grouped report: `Docs/researches/groups/group-001957-693a5d6d5ddf_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/bmc150_magn.h`
- Purpose: public header for BMC150 shared core.
- Important symbols/config: exports `bmc150_magn_regmap_config`, `bmc150_magn_pm_ops`, and common `probe/remove` entry points. Integration role: bus frontends include this to reuse the core. Risks/study notes: interface is intentionally small, so transport code cannot bypass core policy.
