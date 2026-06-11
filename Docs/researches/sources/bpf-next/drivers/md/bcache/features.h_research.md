# Research: sources/bpf-next/drivers/md/bcache/features.h

Source group: `group-002074-5ca776459a95`
Grouped report: `Docs/researches/groups/group-002074-5ca776459a95_research.md`

## `sources/bpf-next/drivers/md/bcache/features.h`
Purpose: defines bcache feature-bit ABI for superblock compatibility handling.
Important symbols/configuration: feature class constants, incompat bits `OBSO_LARGE_BUCKET` and `LOG_LARGE_BUCKET_SIZE`, supported masks, `BCH_HAS_*_FEATURE` macros, generated accessors via `BCH_FEATURE_*_FUNCS`, and unknown-feature checks.
Dependencies/integration: tied to `struct cache_sb` version gating via `BCACHE_SB_VERSION_CDEV_WITH_FEATURES`; used by feature printing and likely mount/open validation elsewhere.
Risks: these values are on-disk compatibility ABI; changing masks or support sets changes how old/new kernels interpret metadata.
Study notes: only incompat features are defined here; compat and ro-compat support masks are currently zero.
