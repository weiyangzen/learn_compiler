# Research: sources/bpf-next/tools/include/linux/gfp.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/gfp.h`
Purpose: small helper layer around GFP allocation flags for tools. Important symbols: `default_gfp(...)`/`__default_gfp(...)` and `gfpflags_allow_blocking()`, which checks `__GFP_DIRECT_RECLAIM`. Dependencies/integration: includes `linux/types.h` and `linux/gfp_types.h`. Risk/study note: `default_gfp` uses variadic macro machinery with `__VA_OPT__`, so compiler support matters.
