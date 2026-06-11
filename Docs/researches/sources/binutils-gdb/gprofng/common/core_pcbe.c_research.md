# Research: sources/binutils-gdb/gprofng/common/core_pcbe.c

Source group: `group-000455-1f0e3777e712`
Grouped report: `Docs/researches/groups/group-000455-1f0e3777e712_research.md`

## `sources/binutils-gdb/gprofng/common/core_pcbe.c`

- Purpose: performance-counter backend for `gprofng` on Intel Family 6 CPUs, plus a minimal generic fallback for AArch64. It maps CPU model/PerfMon version data to named events and exposes a `hdrv_pcbe_api_t` implementation.
- Important symbols/config: `struct events_table_t` describes event encoding (`eventselect`, `unitmask`, `supported_counters`, `cmask`, `attrs`, `msr_offset`). `ARCH_EVENTS` supplies architectural baseline events reused across model tables. `events_fam6_mod*[]` tables are assembled from large macro blocks per Intel microarchitecture. `events_generic[]` maps Linux `perf_event` hardware/software/cache event IDs. `ffc_names[]` is intentionally disabled on Linux because fixed counters are kernel-managed via `perf_event_open`.
- Dependencies: relies on `hwcdrv.h` types/macros (`hdrv_pcbe_api_t`, `Hwcentry`, `eventsel_t`, `PERFCTR_*`, `PERF_COUNT_*`, `GTXT`), and on CPUID helpers (`cpuid_getvendor`, `cpuid_getfamily`, `cpuid_getmodel`, `get_cpuid_info`, `my_cpuid`). The x86 path also depends on CPUID leaf `0xA` semantics.
- Integration role: `core_pcbe_init()` detects vendor/model, sizes GPC/FFC counts, picks `events_table`, and sets `core_impl_name`. `core_pcbe_get_events()` enumerates counter/event name pairs for UI or CLI exposure. `core_pcbe_get_eventnum()` converts a selected event name into encoded selector bits consumed by lower-level counter programming. `hdrv_pcbe_core_api` is the module-facing vtable.
- Risks and study notes: event support is heavily table-driven and manually curated from SDM/libcpc/libpfm, so drift/staleness is an explicit maintenance risk. Events needing `msr_offset`/full PEBS/TSX programming are mostly omitted or marked unsupported, so visible names are a conservative subset. `core_pcbe_get_eventnum()` returns `0` even when no event matches, so callers must detect failure some other way or risk silent misconfiguration. Counter affinity is enforced via `supported_counters`, but generic `raw_hwc_tbl` events are exposed on all GPCs. Adding a new CPU model requires synchronized edits in several other files named in the header comment.
