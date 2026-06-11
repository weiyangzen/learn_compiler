# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-cfg-preload.c

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-cfg-preload.c`
- Purpose: Central preload hook for built-in CoreSight configuration descriptors and feature descriptors.
- Important symbols: `preload_feats[]` and `preload_cfgs[]` collect statically linked descriptors; `preload_owner` tags them as `CSCFG_OWNER_PRELOAD`.
- Integration role: `cscfg_preload()` stores the caller’s owner handle and delegates the actual load to `cscfg_load_config_sets()`.
- Dependencies: depends on ETMv4-only exported descriptors when that config is enabled, and on the syscfg/config management layer (`coresight-syscfg.h`, `coresight-config.h`).
- Study notes: this file is only a registration shim; actual validation, matching, and device instantiation happen elsewhere.
