# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_mocs.c

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mocs.c`
- Purpose: programs platform-specific MOCS/L3 cache control tables and exposes a dump path.
- Important symbols/configuration: large static `xe_mocs_entry` tables per platform, `struct xe_mocs_info` describing register counts and preferred indices (`uc_index`, `wb_index`, `unused_entries_index`), `get_mocs_settings()` platform switch, `xe_mocs_init_early()` for cached index publication, `xe_mocs_init()` for MMIO/MCR programming, and `xe_mocs_dump()` for runtime inspection.
- Dependencies/integration/risks: depends on GT MMIO/MCR writes, forcewake, runtime PM, and platform IDs; reserved/unused entries are deliberately programmed, VF mode skips initialization, and choosing the wrong table/index would affect cacheability semantics across the driver.
