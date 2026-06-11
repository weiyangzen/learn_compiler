# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_features.h

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_features.h`
- Purpose: Static hardware-feature taxonomy for Midgard/Bifrost GPU families.
- Important symbols/config: enumerates `enum panfrost_hw_feature` and per-model bitmasks such as `hw_features_t760`, `hw_features_g76`, `hw_features_g57`; `panfrost_has_hw_feature()` checks runtime-populated feature bitmaps.
- Dependencies/integration/risks/study: consumed heavily by GPU/JM/MMU logic to select workarounds and register programming; the model tables in `panfrost_gpu.c` combine these compile-time masks with probed GPU IDs.
