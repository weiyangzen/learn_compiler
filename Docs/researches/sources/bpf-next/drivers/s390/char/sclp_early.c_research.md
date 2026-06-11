# Research: sources/bpf-next/drivers/s390/char/sclp_early.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_early.c`
- Purpose: early boot SCLP feature discovery and console capability detection, plus IPL information capture.
- Important symbols: global exported `struct sclp_info sclp`, cached `sclp_ipl_info`, `sclp_early_facilities_detect()`, `sclp_early_get_core_info()`, `sclp_early_detect()`, `sclp_early_adjust_va()`.
- Dependencies/integration: consumes `sclp_early_get_info()` and early command helpers from `sclp_early_core.c`; populates facility bits later consumed by runtime SCLP and hotplug code.
- Risks: many fields are conditional on offsets/facility bytes being present in the returned SCCB; console detection only checks mask capabilities after temporarily disabling event notifications.
- Study notes: boot CPU feature flags are derived by scanning the core list for `stap()`’s core ID, not assumed globally.
