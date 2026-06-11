# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4.c

Source group: `group-001414-7e58d6950992`
Grouped report: `Docs/researches/groups/group-001414-7e58d6950992_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4.c`
- Purpose: DCN4/DCN42 adapter layer that initializes the internal mode lib, expands implicit SubVP/phantom streams, runs core mode support/programming calculations, and packs results into the public DML2 programming structures.
- Important symbols: hardcoded baselines `core_dcn4_ip_caps_base` and `core_dcn42_ip_caps_base`; patch helpers `patch_ip_caps_with_explicit_ip_params` and `patch_ip_params_with_ip_caps`; entry points `core_dcn4_initialize`, `core_dcn42_initialize`, `core_dcn4_mode_support`, `core_dcn4_mode_programming`, `core_dcn4_populate_informative`, and `core_dcn4_calculate_mcache_allocation`.
- Dependencies/integration: depends on internal shared types/calculation headers, debug logging, and float math helpers. It bridges `dml2_display_cfg`/`dml2_display_cfg_programming` with lower-level `dml2_core_calcs_*` routines and stage2/stage3 metadata not shown here.
- Risks: both initialize paths assign `subvp_fw_processing_delay_us` from `subvp_pstate_allow_width_us`, which looks like a copy/paste bug; `expand_implict_subvp` and the packer increment stream/plane counts without visible bounds checks; comments contain stale wording (`DCN3x` in DCN4 base), suggesting some fields were forward-ported mechanically.
- Study notes: the implicit-SubVP path is the main complexity. Main streams/planes are duplicated into phantom versions, then later repacked so public outputs still index by main objects while carrying phantom descriptors and pipe regs alongside them. The non-implicit path is much simpler and easier to trace first.
