# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/debug.h

Source group: `group-002729-2ac2fc84fba6`
Grouped report: `Docs/researches/groups/group-002729-2ac2fc84fba6_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/debug.h`
- Purpose: Debug/logging declarations, debug-mask taxonomy, and the `ath11k_dbg` wrapper macro.
- Important symbols/config: `enum ath11k_debug_mask` defines subsystems including `AHB`, `CE`, `CFR`, and `CFR_DUMP`; `ath11k_dbg_str()` maps masks to printable names; `ath11k_dbg` only calls `__ath11k_dbg` when either the runtime bitmask or the tracepoint backend is active.
- Dependencies: Pulls in tracing and debugfs declarations.
- Integration role: Shared instrumentation vocabulary across the driver. The mask enum aligns logs with subsystem ownership and makes debugfs/module-param control possible.
- Risks: No default in `ath11k_dbg_str()` is intentional for exhaustiveness, but callers still get `"<?>"` if an unknown value slips through. Under non-debug builds, debug functions become near-no-ops except trace gating in the macro.
- Study notes: The mask set is a useful roadmap for the codebase’s conceptual subsystems.
