# Research: sources/binutils-gdb/gprofng/src/Sample.h

Source group: `group-000471-429faed3b5de`
Grouped report: `Docs/researches/groups/group-000471-429faed3b5de_research.md`

## `sources/binutils-gdb/gprofng/src/Sample.h`
- Purpose: declares the `Sample` data holder for one experiment sample.
- Important symbols:
  - Accessors for labels, start/end times, number, and `PrUsage`.
  - Private `validate_usage`, raw fields, and `validated` flag.
- Dependencies: `dbe_types.h`; `PrUsage` is forward-declared.
- Integration role: lightweight container used by `Experiment` and sample-selection/overview logic.
- Risks:
  - Raw pointer ownership for `prusage` and C strings is manual.
- Study notes:
  - The class is intentionally narrow and mostly passive outside validation.
