# Research: sources/bpf-next/drivers/md/bcache/features.c

Source group: `group-002074-5ca776459a95`
Grouped report: `Docs/researches/groups/group-002074-5ca776459a95_research.md`

## `sources/bpf-next/drivers/md/bcache/features.c`
Purpose: converts on-disk feature bitmaps into printable strings for sysfs/user reporting.
Important symbols/configuration: `struct feature`, `feature_list[]`, and `compose_feature_string(type)` macro; currently only `BCH_FEATURE_INCOMPAT_LOG_LARGE_BUCKET_SIZE` is named as `"large_bucket"`.
Dependencies/integration: reads feature flags from `c->cache->sb`; paired with definitions in `features.h`.
Risks: output coverage depends entirely on `feature_list[]`; unsupported or unnamed bits will not be described here even if detected elsewhere.
Study notes: the bracket formatting marks enabled features inline; compat, ro-compat, and incompat all share the same formatter pattern.
