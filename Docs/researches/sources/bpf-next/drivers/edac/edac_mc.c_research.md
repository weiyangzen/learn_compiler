# Research: sources/bpf-next/drivers/edac/edac_mc.c

Source group: `group-001279-937be9dd1b3f`
Grouped report: `Docs/researches/groups/group-001279-937be9dd1b3f_research.md`

## `sources/bpf-next/drivers/edac/edac_mc.c`
- Purpose and integration: main EDAC memory-controller core; it allocates `mem_ctl_info` topologies, manages the global MC list and owner lockout, schedules polling, performs software scrubbing, formats labels/locations, and turns driver-supplied error coordinates into user-visible events and counters.
- Important symbols and dependencies: global `mc_devices`, `mem_ctls_mutex`, and single-owner `edac_mc_owner`; `edac_mc_alloc()` builds `mem_ctl_info`, csrows, channels, and dimms from a layer description; `edac_mc_add_mc_with_groups()` registers sysfs/debugfs and polling; `edac_mc_handle_error()` expands top/mid/low layer coordinates into DIMM labels, location strings, compat csrow/channel counters, and then calls `edac_raw_mc_handle_error()`; `edac_mc_scrub_block()` optionally invokes `edac_atomic_scrub()` for SW scrub mode. Depends on sysfs/debugfs helpers and RAS tracepoints.
- Risks and study notes: only one EDAC MC owner module can be active at a time, explicitly to avoid clashes with alternate reporters like GHES; the API still maintains legacy csrow/channel compatibility alongside the newer layer model, so ambiguous mappings degrade to controller-wide or “unknown memory” reporting; software scrubbing only runs for CE reports when `scrub_mode == SCRUB_SW_SRC`.
