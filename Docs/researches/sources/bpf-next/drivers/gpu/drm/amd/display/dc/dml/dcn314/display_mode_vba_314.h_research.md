# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.h

Source group: `group-001407-b91d23e1f0a4`
Grouped report: `Docs/researches/groups/group-001407-b91d23e1f0a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.h`
Purpose: tiny public header for the DCN3.14 display mode / VBA layer. It exposes the entry points that higher-level code uses to recalculate mode support and writeback clock requirements.

Important symbols/configuration:
- `dml314_recalculate(struct display_mode_lib *mode_lib)`: likely top-level recomputation hook for the DCN3.14 model instance.
- `dml314_ModeSupportAndSystemConfigurationFull(...)`: full mode-support/system-config evaluation entry.
- `dml314_CalculateWriteBackDISPCLK(...)`: computes writeback DISPCLK from pixel format, clocks, scaling ratios, taps, widths, `HTotal`, and line buffer size.

Dependencies:
- Depends on `struct display_mode_lib` and `enum source_format_class` definitions from other DML headers.
- Pure declaration file; no local constants or inline logic.

Integration role:
- This is part of the ABI surface inside the AMD DML block for DCN3.14.
- The writeback function is especially important because it exposes a stable, parameter-heavy interface that other DC code can call without knowing implementation details.

Risks:
- No type-level units are encoded; callers must supply MHz, ratios, taps, and pixel counts correctly.
- Header alone gives no contract on valid ranges or error handling.

Study notes:
- Read this together with the corresponding `.c` implementation to understand how `display_mode_lib` state is mutated and how writeback clock budgeting is derived.
- The narrow API suggests most state lives in `mode_lib`, not in explicit function parameters.
