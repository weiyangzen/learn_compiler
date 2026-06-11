# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn30/display_mode_vba_30.h

Source group: `group-001404-6cc3152ccebb`
Grouped report: `Docs/researches/groups/group-001404-6cc3152ccebb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn30/display_mode_vba_30.h`
Purpose: public interface for the DCN3.0 VBA implementation in `display_mode_vba_30.c`.

Important symbols/configuration:
- Declares four exported functions:
  - `dml30_recalculate(struct display_mode_lib *mode_lib)`
  - `dml30_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib)`
  - `dml30_CalculateWriteBackDISPCLK(...)`
  - `dml30_CalculateBytePerPixelAnd256BBlockSizes(...)`
- Uses a simple include guard `__DML30_DISPLAY_MODE_VBA_H__`.

Dependencies:
- Requires prior visibility of `struct display_mode_lib` and the relevant enums used in function signatures; those come from surrounding DML/DC headers, not this header itself.

Integration role:
- Exposes the main recalculation/validation entry points plus two reusable helper routines for byte-per-pixel/block geometry and writeback DISPCLK estimation.
- Serves as the narrow callable surface of an otherwise mostly file-local implementation.

Risks:
- The header exports only a small subset of the `.c` functionality; consumers must depend on side effects in `mode_lib->vba`, not richer typed result objects.
- Since the header does not include its prerequisite type definitions itself, include-order correctness matters.

Study notes:
- This header is intentionally minimal; the real behavioral contract lives in the shared `display_mode_lib`/`vba` structures and the `.c` implementation.
- The two helper exports are good anchors for understanding shared calculations reused outside the full solver.
