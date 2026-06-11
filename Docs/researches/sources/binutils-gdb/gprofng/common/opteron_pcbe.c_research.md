# Research: sources/binutils-gdb/gprofng/common/opteron_pcbe.c

Source group: `group-000457-3ce2a02061c7`
Grouped report: `Docs/researches/groups/group-000457-3ce2a02061c7_research.md`

## `sources/binutils-gdb/gprofng/common/opteron_pcbe.c`
Purpose: AMD x86 performance-counter backend definition for older Opteron/Athlon64 and Family 10h processors, with PAPI-style generic aliases and event-number translation.

Important symbols/configuration:
- Data models: `amd_event_t` for raw event definitions (`name`, event code, valid umask bits) and `amd_generic_event_t` for generic-name-to-raw-name mappings.
- Macro-built tables: `AMD_cmn_events`, `OPT_events`, `AMD_FAMILY_10h_cmn_events`, plus matching generic alias tables.
- `opt_pcbe_init()`: selects the active event tables and documentation string from CPUID vendor/family/model.
- `opt_pcbe_get_events()`: enumerates all visible events for each of four counters and also forwards any `raw_hwc_tbl` entries that use perf-event typed definitions.
- `opt_pcbe_get_eventnum()`: maps a raw or generic event name to hardware selector bits and allowed user-umask mask.
- `hdrv_pcbe_opteron_api`: exported backend vtable.

Dependencies/integration:
- Depends on `hwcdrv.h` for CPUID helpers, `Hwcentry`, callback types, and eventsel macros like `EXTENDED_EVNUM_2_EVSEL` and `PERFCTR_UMASK_SHIFT`.
- Feeds the broader hardware-counter driver layer with AMD-specific event discovery and encoding logic.

Risks/quirks visible in the code:
- Zen3/Zen4 handling in `opt_pcbe_init()` sets only `amd_impl_name`; it does not populate `amd_events` or `amd_generic_events`, so newer-family support here appears name-only.
- `opt_pcbe_get_eventnum()` treats the “no tables” case as success with `*eventsel = 0`, implying special handling elsewhere; on its own, that is easy to misuse.
- Coverage is explicitly family-limited and table-driven; new AMD families require manual updates to event tables and generic mappings.
- Generic aliases intentionally disable user umask extension by returning `event_valid_umask = 0`.

Study notes:
- `opt_pcbe_ncounters()` hard-codes four PMCs.
- `raw_hwc_tbl` bridging means perf-event-based raw definitions can supplement or bypass the legacy AMD tables, which is likely how newer paths integrate.
