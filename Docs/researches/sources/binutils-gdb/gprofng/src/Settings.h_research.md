# Research: sources/binutils-gdb/gprofng/src/Settings.h

Source group: `group-000471-429faed3b5de`
Grouped report: `Docs/researches/groups/group-000471-429faed3b5de_research.md`

## `sources/binutils-gdb/gprofng/src/Settings.h`
- Purpose: declares the `Settings` configuration object and exposes accessors/mutators used by session/view code.
- Important symbols:
  - Public APIs for rc loading, tab/state management, name/view/compare/print modes, annotation controls, timeline controls, pathmaps, and load-object expansion.
  - Protected storage for both raw rc strings and processed values.
  - Friend declarations for `DbeView` and `DbeSession`, which explains why many fields are not fully encapsulated.
- Dependencies: `gp-defs.h`, `Histable.h`, `MemorySpace.h`, `Metric.h`, `dbe_types.h`, `dbe_structs.h`, `enums.h`, `vec.h`, regex, and forward declarations.
- Integration role: shared settings model passed between application/session/view layers.
- Risks:
  - Mixed ownership model: some getters return borrowed pointers, others return duplicated strings.
  - Large mutable state surface plus friend access makes invariants easy to violate.
- Study notes:
  - `print_mode` here uses an enum named `PrintMode`, distinct from `Print_mode` in `Print.h`.
  - `preload_libdirs` is public data rather than accessor-based state.
