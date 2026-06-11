# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_huc.h

Source group: `group-001684-5651ab69e2b9`
Grouped report: `Docs/researches/groups/group-001684-5651ab69e2b9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_huc.h`
- Purpose: HuC state definition and public API.
- Important types: `enum intel_huc_delayed_load_status`, `enum intel_huc_authentication_type`, and `struct intel_huc` holding firmware object, per-auth status registers/masks, delayed-load fence/timer/notifier, GSCCS packet VMA, and `loaded_via_gsc`.
- Important helpers: `intel_huc_is_supported/wanted/used`, `intel_huc_is_loaded_by_gsc`, and `intel_huc_wait_required()`.
- Dependencies: pulls in firmware abstractions (`intel_uc_fw.h`, `intel_huc_fw.h`), SW fence support, notifier/timer headers, and MMIO register definitions.
- Integration role: consumed by `intel_uc`, HuC firmware helpers, and debugfs/status code.
- Risk/study note: `intel_huc_wait_required()` is the key contract for callers that must block on asynchronous GSC auth; the delayed-load fence semantics matter more than raw firmware status.
