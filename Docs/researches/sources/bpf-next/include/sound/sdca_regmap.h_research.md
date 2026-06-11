# Research: sources/bpf-next/include/sound/sdca_regmap.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/sdca_regmap.h`
- Purpose: SDCA-aware regmap policy/query API.
- Important symbols/config: per-register predicates `sdca_regmap_readable()`, `sdca_regmap_writeable()`, `sdca_regmap_volatile()`, `sdca_regmap_deferrable()`, and `sdca_regmap_mbq_size()`; constant/default/init population and write helpers.
- Dependencies/integration/risk: consumes parsed `sdca_function_data` to derive regmap behavior and initial programming, bridging the spec model in `sdca_function.h` to Linux regmap setup. Study note: the split between constants, defaults, and init writes suggests three distinct programming phases that drivers must not conflate.
