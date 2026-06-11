# Research: sources/binutils-gdb/gprofng/src/SourceFile.cc

Source group: `group-000471-429faed3b5de`
Grouped report: `Docs/researches/groups/group-000471-429faed3b5de_research.md`

## `sources/binutils-gdb/gprofng/src/SourceFile.cc`
- Purpose: manages source-file metadata, lazy source loading, source-line indexing, and association of source lines with functions and `DbeLine` objects.
- Important symbols:
  - Constructor sets file metadata, allocates `DbeFile`, initializes per-file function map, and synthesizes a `Histable` id using `Histable::SOURCEFILE`.
  - `readSource` loads the whole file, splits it into NUL-terminated lines in place, records inode/mtime, and validates existing `DbeLine` references.
  - `find_dbeline` returns or creates a `DbeLine`, with per-function variants linked by `dbeline_func_next`.
  - `get_functions` lazily forces all load objects/modules to `read_stabs()` so function associations for this source are populated.
- Dependencies: `DbeSession`, `Function`, `DbeFile`, `LoadObject`, `Module`, `DefaultMap`, `util`.
- Integration role: provides the source-side identity and line mapping used by annotated source/disassembly and line-level histograms.
- Risks:
  - Full-file read into memory can be expensive for large source files.
  - `get_functions` triggers a global walk over all load objects/modules in the session, so a seemingly local query has broad side effects and cost.
  - `set_name` duplicates the string without freeing any prior name.
- Study notes:
  - Source lines are stored as pointers into one owned backing buffer at `srcLines->get(0)`.
  - `dbeLines` caches line objects even before source text is loaded; `lines` is used once source-backed indexing is available.
