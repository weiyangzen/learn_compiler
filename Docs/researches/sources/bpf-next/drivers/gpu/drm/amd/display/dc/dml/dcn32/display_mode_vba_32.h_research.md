# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_mode_vba_32.h

Source group: `group-001408-b45fec895a29`
Grouped report: `Docs/researches/groups/group-001408-b45fec895a29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_mode_vba_32.h`

Purpose: minimal public header for the DCN3.2 VBA implementation. It exposes the two entrypoints and defines tuning/debug macros used by the `.c` file.

Important symbols/configuration:
- `dml32_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib);`
- `dml32_recalculate(struct display_mode_lib *mode_lib);`
- Debug/behavior toggles:
  - `__DML_VBA_DEBUG__` enables verbose tracing.
  - `__DML_VBA_ALLOW_DELTA__` gates behavior that intentionally differs from the original VBA model.
- Model constants:
  - `__DML_VBA_MIN_VSTARTUP__` starting point for prefetch/vstartup search.
  - `__DML_ARB_TO_RET_DELAY__`, `__DML_MIN_DCFCLK_FACTOR__`, `__DML_MAX_VRATIO_PRE__`, `__DML_MAX_BW_RATIO_PRE__`, `__DML_VBA_MAX_DST_Y_PRE__`.
  - Memory/clock thresholds: `MEM_STROBE_FREQ_MHZ`, `DCFCLK_FREQ_EXTRA_PREFETCH_REQ_MHZ`, `MEM_STROBE_MAX_DELIVERY_TIME_US`.
  - Sentinel BPP values: `BPP_INVALID`, `BPP_BLENDED_PIPE`.

Dependencies:
- Includes `../display_mode_enums.h` for display/DML enum types.
- Forward-declares `struct display_mode_lib`; the concrete layout is defined elsewhere.

Integration role:
- Serves as the narrow API boundary for this DCN3.2 validation module.
- Macros here directly shape search bounds and threshold behavior in the implementation, so they are effectively part of the algorithm contract.

Risks:
- These constants are “magic numbers” with sparse explanation; changing them shifts scheduling/acceptance behavior globally.
- Compile-time debug/delta switches can change observability or semantics without any runtime trace in the API.

Study notes:
- Treat this header as the file that names the public entrypoints and the key algorithm knobs.
- The most important constants to understand alongside the `.c` file are `__DML_VBA_MIN_VSTARTUP__`, `__DML_MAX_VRATIO_PRE__`, and the strobe/DCFCLK thresholds, because they directly affect prefetch feasibility logic.
