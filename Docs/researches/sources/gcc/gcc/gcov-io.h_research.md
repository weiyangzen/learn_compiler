# Research: sources/gcc/gcc/gcov-io.h

## Purpose
`gcov-io.h` is both the format specification and the public API surface for GCC coverage data files. It documents the `.gcno`, `.gcda`, and gcov filename-stream layouts, defines tag/counter constants, and declares the shared I/O functions used by the compiler, gcov tools, and libgcov.

## Important APIs/Data Structures
- Format-level constants:
  `GCOV_DATA_SUFFIX`, `GCOV_NOTE_SUFFIX`, `GCOV_DATA_MAGIC`, `GCOV_NOTE_MAGIC`, `GCOV_FILENAME_MAGIC`, `GCOV_WORD_SIZE`.
- Record tags and helpers:
  `GCOV_TAG_FUNCTION`, `GCOV_TAG_BLOCKS`, `GCOV_TAG_ARCS`, `GCOV_TAG_CONDS`, `GCOV_TAG_PATHS`, `GCOV_TAG_LINES`, `GCOV_TAG_OBJECT_SUMMARY`, plus macros to compute record lengths, counter tags, nesting relationships, and tag masks.
- Counter inventory:
  the `GCOV_COUNTER_*` enum is generated from `gcov-counter.def`.
- Data structures:
  `gcov_kvp` for linked-list value/count pairs and `gcov_summary` for run-count summary data.
- Function declarations cover file opening/closing, raw reads and writes, tag-length backpatching, summary reading, filename writing, string reading, stream synchronization, and timestamp retrieval.

## Control Flow
The header itself has no runtime flow, but it defines the expected format flow:
- fixed file header with magic/version/stamp
- a flat sequence of tagged records with explicit byte lengths
- counter records derived from counter indices
- hierarchical tag numbering encoded into the tag value

It also encodes build-role flow through macros:
- `IN_LIBGCOV` means runtime library build
- `IN_GCOV` means gcov tool build
- positive `IN_GCOV` exposes additional functions for full tools
- otherwise the compiler build path is active

## Dependencies
- Includes `version.h`
- Relies on GCC-side types and macros outside libgcov builds, such as `gcc_assert`, `fatal_error`, `input_location`, and target-dependent integer typedefs
- Pulls in `gcov-counter.def` to materialize the counter enum

## Integration Points
- Shared by producer and consumer sides of the coverage ecosystem: GCC proper, `gcov`, `gcov-tool`, `gcov-dump`, and libgcov.
- The documented tag and counter constants are the glue between emitted files and all downstream readers.
- Higher-level tools depend on the helper macros for tag classification, record sizing, and counter-tag conversion.

## Risks
- The header explicitly warns that the prose format documentation may be outdated; consumers should prefer machine-readable gcov output instead of hand-parsing files directly.
- Counter ordering is tightly constrained, especially the contiguous value-profiling range.
- Build-mode macros substantially alter typedefs, linkage, and visible APIs, so misuse can create subtle ABI or behavior mismatches.
- The comments describe strict read/write usage rules; violating them risks file corruption.

## Test/Build Signals
- The enum and tag macros provide strong compile-time signals: a broken counter list or inconsistent tag arithmetic will surface quickly in includers.
- Version/magic constants enable format-compatibility tests across producer and consumer binaries.
- Length macros, tag hierarchy helpers, and summary structure layout are core invariants for parser/generator regression tests.
