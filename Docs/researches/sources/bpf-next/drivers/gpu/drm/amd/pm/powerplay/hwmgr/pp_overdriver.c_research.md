# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_overdriver.c

Source group: `group-001584-43cbccac5f94`
Grouped report: `Docs/researches/groups/group-001584-43cbccac5f94_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_overdriver.c`
- Purpose: embeds a large sentinel-terminated `vega10_fuses_default[]` lookup table and exposes `pp_override_get_default_fuse_value()` to fetch a default fuse record by 64-bit key.
- Important symbols: `struct phm_fuses_default` fields are the returned payload (`VFT2_*`, `VFT1_*`, `VFT0_*`); the table ends with an all-zero record; success returns `0`, miss returns `-EINVAL`.
- Dependencies/integration: depends only on `pp_overdriver.h` and kernel errno definitions; this is a pure data/provider module, likely used by higher-level power/AVFS override code that already knows the fuse key.
- Risks/study notes: lookup is O(n) linear scan over a very large static table; `result` is assumed non-NULL; manual field-by-field copy duplicates struct layout knowledge instead of `*result = list[i]`; the sentinel convention is critical to safe traversal.
