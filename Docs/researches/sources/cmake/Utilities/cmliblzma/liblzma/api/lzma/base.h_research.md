# Research: sources/cmake/Utilities/cmliblzma/liblzma/api/lzma/base.h

## Purpose
`base.h` defines the shared foundation of the liblzma API: common boolean and return types, stream actions, custom allocator hooks, the `lzma_stream` state carrier, and generic lifecycle functions used by essentially every encoder and decoder.

## Important APIs/data structures
Key enums are `lzma_ret` and `lzma_action`. Important structs are `lzma_allocator` and `lzma_stream`, with `LZMA_STREAM_INIT` providing the canonical initializer. Core functions are `lzma_code`, `lzma_end`, `lzma_get_progress`, `lzma_memusage`, `lzma_memlimit_get`, and `lzma_memlimit_set`.

## Control flow
The intended lifecycle is documented explicitly: initialize `lzma_stream`, call a format/filter-specific initializer from other headers, run repeated `lzma_code` calls using one of the `lzma_action` values, query progress or memory as needed, and finally release internals with `lzma_end`. `lzma_action` semantics are stateful: after flush/finish actions start, callers must keep using the same action until `LZMA_STREAM_END`.

## Dependencies
This file is protected by `LZMA_H_INTERNAL` and is meant to be reached through `lzma.h`. It relies on the integer and attribute macros established by the umbrella header.

## Integration points
All higher-level APIs in `container.h`, `filter.h`, `block.h`, and `index.h` are defined in terms of `lzma_stream`, `lzma_ret`, allocator rules, and `lzma_code`. `check.h` also references `lzma_stream` for `lzma_get_check`.

## Risks
This file defines the main misuse boundary. Wrong `lzma_action` transitions, invalid `next_in`/`next_out` fields, or allocator lifetime mistakes lead to `LZMA_PROG_ERROR` or undefined behavior. The allocator rules differ between single-threaded and multithreaded usage, which is easy to get wrong.

## Test/build signals
The main signals are API contract tests: stream init/reuse, finish/flush sequences, memory-limit adjustments, and allocator substitution. Regression notes in comments around `LZMA_MEMLIMIT_ERROR` also imply version-sensitive behavior worth preserving in tests.
