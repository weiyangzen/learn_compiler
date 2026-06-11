# Research: sources/bpf-next/drivers/soundwire/intel_init.c

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/intel_init.c`
- Purpose: controller-level init library that fans out one Intel controller into per-link auxiliary devices, tracks them in `sdw_intel_ctx`, and provides exported probe/startup/exit/wake entry points.
- Important symbols/config:
  - `intel_link_dev_register()` builds each `sdw_intel_link_dev`, fills `link_res` differently for legacy vs `res->ext` platforms, then registers the auxiliary device.
  - `sdw_intel_probe_controller()` allocates context, creates one link device per enabled bit in `link_mask`, links `cdns`, and builds a flat peripheral array from all bus slave lists.
  - `sdw_intel_startup_controller()` calls `intel_link_startup()` per link and pins parent runtime PM if clock-stop quirks are absent.
  - Exported APIs: `sdw_intel_probe()`, `sdw_intel_startup()`, `sdw_intel_exit()`, `sdw_intel_process_wakeen_event()`, `sdw_intel_thread()`.
- Dependencies/integration:
  - Consumer-facing library for higher-level Intel audio drivers that already discovered resources in `struct sdw_intel_res`.
  - Depends on auxiliary bus, runtime PM, and the link auxdriver.
- Risks:
  - `sdw_intel_startup_controller()` ignores the return value of `intel_link_startup()`.
  - Probe allocates/links devices before collecting `link->cdns`; partial failures require careful unwind.
  - Manual allocation is deliberate, so callers must pair exports correctly to avoid leaks.
- Study notes: this is not the hardware driver itself; it is the controller orchestration layer that manufactures the per-link devices the auxdriver binds to.
