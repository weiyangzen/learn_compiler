# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pmdemand.h

Source group: `group-001665-2e90f9be8e12`
Grouped report: `Docs/researches/groups/group-001665-2e90f9be8e12_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pmdemand.h`
- Purpose: declaration surface for PM Demand initialization, state capture, atomic-check, and commit-phase hooks.
- Important symbols/configuration: init helpers, `intel_pmdemand_init_pmdemand_params`, port-clock/PHY update helpers, DBUF programming, and pre/post plane update hooks.
- Dependencies: forward declarations for display, encoder, atomic, plane, and global-state types.
- Integration role: lets the wider display atomic pipeline treat PM Demand as a first-class global state participant.
- Risks: header/implementation naming drift is visible in `intel_pmdemand_update_phys_mask(..., bool clear_bit)` while the implementation interprets the boolean as `set_bit`; callers likely follow implementation semantics, but the declaration name is misleading.
- Study notes: read together with `intel_pmdemand.c`; almost every exported function is part of the atomic sequencing contract.
