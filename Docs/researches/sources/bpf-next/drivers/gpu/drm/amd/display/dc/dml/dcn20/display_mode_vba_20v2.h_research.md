# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_mode_vba_20v2.h

Source group: `group-001400-24df99a801e2`
Grouped report: `Docs/researches/groups/group-001400-24df99a801e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_mode_vba_20v2.h`

- Purpose: minimal public interface for the DCN20v2 VBA implementation.
- Exported API:
  - `dml20v2_recalculate(struct display_mode_lib *mode_lib);`
  - `dml20v2_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib);`
- Dependencies:
  - Relies on the caller already knowing `struct display_mode_lib`; this header does not include the defining header itself.
- Integration role:
  - Separates the large calculation engine from callers in the DML/display pipeline code. One entry point appears intended for incremental recomputation, the other for full mode-support validation/system configuration.
- Risks/study notes:
  - The header is intentionally tiny; understanding semantics requires the `.c` implementation and the shared `display_mode_lib` data model.
  - Because there are only function declarations, ABI surface is small, but both APIs are stateful and mutate the passed `mode_lib`.
