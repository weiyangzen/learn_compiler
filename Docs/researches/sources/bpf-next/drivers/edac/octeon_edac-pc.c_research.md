# Research: sources/bpf-next/drivers/edac/octeon_edac-pc.c

Source group: `group-001282-56f1614507de`
Grouped report: `Docs/researches/groups/group-001282-56f1614507de_research.md`

## `sources/bpf-next/drivers/edac/octeon_edac-pc.c`
- Purpose: EDAC wrapper for Octeon primary cache errors (I-cache/D-cache) delivered via a notifier rather than direct polling/MMIO.
- Important symbols:
  - `struct co_cache_error` binds a notifier to an `edac_device_ctl_info`.
  - `co_cache_error_event()` reads CP0 cache-error registers, logs details, and maps I-cache errors to CE and D-cache errors to CE/UE depending on the event severity.
  - Probe allocates a CPU/cache EDAC device sized for `num_possible_cpus()` and registers with external notifier hooks.
- Dependencies: external Octeon notifier APIs (`register_co_cache_error_notifier`), CP0 helper functions, per-CPU cached error array `cache_err_dcache[]`, and EDAC device core.
- Integration role: platform driver `octeon_pc_edac`; it turns architecture-specific cache exception notifications into EDAC events.
- Risks: semantics depend on external notifier/event conventions; CE vs UE classification for D-cache errors is event-driven rather than decoded from the register bits alone.
- Study notes: this file is mostly glue code around a notifier interface.
