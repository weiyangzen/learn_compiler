# Research: sources/binutils-gdb/gprofng/src/ArchiveExp.cc

Source group: `group-000463-135b0c11daa7`
Grouped report: `Docs/researches/groups/group-000463-135b0c11daa7_research.md`

## `sources/binutils-gdb/gprofng/src/ArchiveExp.cc`
- Purpose: specialized `Experiment` subclass logic for reading archived experiments and linking load objects into founder archives.
- Important symbols/config:
  - Constructor initializes archive flags, locates experiment directory, and loads log metadata.
  - `read_data(int s_option)`: reads archives/map/java classes and, for “used only” modes, resolves frame info and marks referenced functions/modules/load objects/source files as used.
  - `createLinkToFndrArchive()`: creates symlinks from per-experiment archive entries to founder-level archive content keyed by checksum.
- Dependencies/integration:
  - Uses `Experiment` APIs such as `read_archives()`, `read_map_file()`, `read_frameinfo_file()`, `callTree()`.
  - Traverses `CallStack`, `LoadObject`, `Function`, `Module`, `DbeFile`, and data descriptors.
- Integration role: archive import path that minimizes copied data and supports pruning to only used binaries/sources.
- Risks:
  - Symlink creation and directory creation are error-prone filesystem operations with stderr-only reporting.
  - “Used object” marking depends on fully realized call-stack and histable relationships; partial/malformed experiment data can under-mark content.
- Study notes: the “used only” path is important for understanding how archive slimming is driven from resolved call stacks rather than raw file lists.
