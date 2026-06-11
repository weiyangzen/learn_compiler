# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_utils.h

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_utils.h`
- Purpose: tiny atomic flag-manipulation helpers shared across the driver.
- Important symbols/config: `aq_utils_obj_set`, `aq_utils_obj_clear`, `aq_utils_obj_test`.
- Dependencies/integration: used for NIC/hardware/PTP status flags in both control and interrupt paths.
- Risks/study notes: wrappers use `atomic_cmpxchg` loops on an `atomic_t` treated as a bitmask; callers rely on them for state transitions, but there is no richer ordering or lock annotation here.
