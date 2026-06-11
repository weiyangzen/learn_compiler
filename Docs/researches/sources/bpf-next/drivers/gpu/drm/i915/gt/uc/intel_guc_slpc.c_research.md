# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_slpc.c

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_slpc.c`
- Purpose: implements GuC-managed SLPC frequency control: shared-memory setup, reset/query actions, min/max softlimits, temporary waitboost, power-profile control, strategy selection, and debug printing.
- Important symbols/config: support gating (`Gen12+` and GuC submission), `slpc_shared_data_reset()`, `slpc_reset()/query_task_state()`, frequency setters/getters, waitboost worker, RP value discovery, power/media strategy setters, and `intel_guc_slpc_enable()`.
- Dependencies/integration: depends on GuC CT send path, runtime PM, RPS caps/frequency conversion, SLPC shared-data ABI, and PM interrupt masking; exported state surfaces through debugfs/sysfs-adjacent control paths elsewhere.
- Risks/study notes: state changes mix cached software limits with live firmware state and async boost activity under `slpc->lock`; server-part handling special-cases “min=RPmax”; several setters normalize transport failures to `-EIO`, so study both user-visible and firmware-visible error paths together.
