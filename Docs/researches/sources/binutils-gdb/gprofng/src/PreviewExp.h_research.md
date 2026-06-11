# Research: sources/binutils-gdb/gprofng/src/PreviewExp.h

Source group: `group-000471-429faed3b5de`
Grouped report: `Docs/researches/groups/group-000471-429faed3b5de_research.md`

## `sources/binutils-gdb/gprofng/src/PreviewExp.h`
- Purpose: declares the lightweight preview-only experiment wrapper.
- Important symbols:
  - Overrides `experiment_open`.
  - `preview_info` exposes the preview payload.
  - `getArgList` forwards `uarglist` from `Experiment`.
- Dependencies: `Experiment`, `vec`, and `Emsgqueue` via the implementation.
- Integration role: small adapter layer on top of `Experiment` for non-full-open workflows.
- Risks:
  - `is_group` is plain `int`; lifecycle/state is simple but manually managed.
- Study notes:
  - No additional data model beyond `is_group`; almost all behavior is inherited.
