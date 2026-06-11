# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_shared_types.h

Source group: `group-001415-5af079d6ba3a`
Grouped report: `Docs/researches/groups/group-001415-5af079d6ba3a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_shared_types.h`
- Purpose: the central internal type bank for DML2 core calculations. It defines constants, internal enums, pipe/IP/SOC/programming/support structs, scratch locals, calculator parameter bundles, and the top-level `dml2_core_internal_display_mode_lib`.
- Important symbols: `dml2_core_ip_params`, `dml2_core_internal_DmlPipe`, `dml2_core_internal_mode_support_info`, `dml2_core_internal_mode_support`, `dml2_core_internal_mode_program`, `dml2_core_internal_scratch`, `dml2_core_internal_display_mode_lib`, `dml2_core_calcs_mode_support_ex`, `dml2_core_calcs_mode_programming_ex`.
- Dependencies: imports external/top-level display and type headers, then fans those through almost every internal interface. `__DML_VBA_DEBUG__` is enabled here, so debug logging is a compile-time property of this subtree.
- Integration role: effectively the shared memory contract between support calculation, programming calculation, PM/DPM mapping, and register extraction. The many `*_params` structs also document the calculator decomposition.
- Risks/study notes: this file is structurally critical and fragile. There is extensive duplication between mode-support and mode-programming fields, many plane-indexed arrays keyed by `DML2_MAX_PLANES`, and large scratch structs that likely impact stack/instance size. Study it as the schema for all later files, especially the bandwidth/watermark fields and the plane/pipe bookkeeping arrays.
