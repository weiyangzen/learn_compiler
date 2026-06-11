# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power_well.h

Source group: `group-001654-e6ba7b10e23d`
Grouped report: `Docs/researches/groups/group-001654-e6ba7b10e23d_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power_well.h`
- Purpose: type definitions and public API for concrete power wells, including iteration macros, well IDs, instance/descriptor metadata, and exported well/DC helper functions.
- Important symbols: `enum i915_power_well_id`, `struct i915_power_well_instance`, `struct i915_power_well_desc`, `struct i915_power_well`, `for_each_power_well`, `for_each_power_well_reverse`, plus exported ops-table declarations.
- Metadata model: an instance gives a name, a domain-list pointer, optional unique ID, and a per-platform payload union (`vlv.idx`, `bxt.phy`, `hsw.idx`, `xelpdp.aux_ch`). A descriptor attaches shared ops and flags such as `always_on`, `has_fuses`, `fixed_enable_delay`, `is_tc_tbt`, and `irq_pipe_mask`.
- Dependencies: builds on `intel_display_power.h` for domain bitmaps and on `intel_dpio_phy.h` for Cherryview helpers.
- Integration role: this header is the bridge between the logical power-domain layer and the platform descriptor/ops layers.
- Risks: `for_each_power_well_reverse` performs pointer arithmetic against the start of the array; it assumes `power_well_count > 0` and conventional signed pointer-difference behavior, so callers must avoid empty arrays. Unique IDs are only required for directly looked-up wells; others should stay `DISP_PW_ID_NONE`.
- Study notes: the comments explain the intended separation between directly addressable wells and purely domain-managed wells. When reading `intel_display_power_map.c`, this header defines what each static initializer field means.
