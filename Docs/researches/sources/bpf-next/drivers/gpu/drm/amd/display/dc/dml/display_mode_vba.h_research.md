# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_mode_vba.h

Source group: `group-001411-d8c6990abe42`
Grouped report: `Docs/researches/groups/group-001411-d8c6990abe42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_mode_vba.h`
- Purpose: public declarations for the VBA layer plus the full `struct vba_vars_st`, which is the central mutable state block for DML mode-support, watermark, and bandwidth calculations.
- Important symbols: the `dml_get_attr_decl` and `dml_get_pipe_attr_decl` macros declare the getter surface exported by `display_mode_vba.c`. `ModeSupportAndSystemConfiguration()`, `CalculateMinAndMaxPrefetchMode()`, and `CalculateWriteBackDISPCLK()` are the other main APIs. `vba_vars_st` contains copied inputs (`ip`, `soc`), per-plane/per-state arrays, intermediate scratch values, final outputs, and caches like `cache_pipes[]` and `pipe_plane[]`.
- Dependencies: depends on many DML types and constants defined elsewhere such as `ip_params_st`, `soc_bounding_box_st`, `display_e2e_pipe_params_st`, `DmlPipe`, `Watermarks`, `DC__NUM_DPP__MAX`, and `DC__VOLTAGE_STATES`.
- Integration role: acts as the ABI between multiple DML calculation phases. Most other DML code reads or writes fields on this struct instead of passing explicit argument bundles.
- Risks: this struct is extremely large, mutation-heavy, and contains many similarly named fields (`DCCEnable` vs `DSCEnable`, `OutputBPP` vs `OutputBpp`, cached vs per-state vs “this state”), which makes misuse easy. The presence of many `dummy_*` fields and “Missing from VBA” comments shows it is preserving spreadsheet/HW-model shape, so layout and naming stability matter more than cleanliness.
- Study notes: understanding the field naming convention helps. Arrays indexed by `DC__NUM_DPP__MAX` are usually per active plane/pipe; `[DC__VOLTAGE_STATES][2]` patterns represent per-voltage and prefetch-mode variants; “Final”, “ThisState”, and “PerState” suffixes usually indicate progressively later calculation stages.
