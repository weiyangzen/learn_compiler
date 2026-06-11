# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn21/display_mode_vba_21.h

Source group: `group-001402-6c7be29881f5`
Grouped report: `Docs/researches/groups/group-001402-6c7be29881f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn21/display_mode_vba_21.h`

- Purpose: minimal public interface for the DCN2.1 VBA implementation.
- Important symbols:
  - `dml21_recalculate(struct display_mode_lib *mode_lib);`
  - `dml21_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib);`
- Dependencies:
  - Depends on `struct display_mode_lib` being visible to includers via other headers; this header itself does not include that definition.
  - Protected by include guard `__DML21_DISPLAY_MODE_VBA_H__`.
- Integration role:
  - Exposes the two operational entry points from the `.c` file: a shorter recomputation routine and a fuller mode-support/system-configuration routine.
- Risks:
  - The header provides no contract comments, parameter ownership rules, or constness; callers must know that both functions operate by mutating `mode_lib->vba`.
- Study notes:
  - This header is intentionally thin; most semantic understanding must come from the implementation file and the `display_mode_lib`/`vba` structure definitions in included DML headers.
