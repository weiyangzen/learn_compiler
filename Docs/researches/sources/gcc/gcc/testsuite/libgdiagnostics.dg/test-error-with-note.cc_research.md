# Research: sources/gcc/gcc/testsuite/libgdiagnostics.dg/test-error-with-note.cc

## Purpose
Provides the C++ wrapper equivalent of the grouped error-plus-note scenario, verifying that `libgdiagnostics++.h` preserves the same user-visible behavior as the C API.

## Important APIs/Data Structures
Uses RAII-style wrappers `libgdiagnostics::manager`, `libgdiagnostics::group`, and the diagnostic object returned by `begin_diagnostic`. Key methods are `new_file`, `add_text_sink`, `new_location_from_file_line_column`, `new_location_from_range`, `set_location`, and `finish`.

## Control Flow
`main` creates a manager, registers a text sink, builds a file/range over `PRINT "hello world!";`, opens a scoped `group`, emits an error, emits a note, and returns. The lifetime of the group object encodes begin/end grouping.

## Dependencies
Depends on `libgdiagnostics++.h` and GCC dg directives embedded in comments.

## Integration Points
Acts as a parity test between the C++ wrapper API and the lower-level C interface used elsewhere in the suite. Unlike the C version, this file only checks text output and does not set up a SARIF sink.

## Risks
Because the group lifetime is implicit in RAII, wrapper bugs in destructors or move/copy behavior could alter grouping semantics. The test does not cover structured-output sinks, so SARIF-specific regressions would escape here.

## Test/Build Signals
Passing requires exact stderr text and caret rendering for both the error and note. It is a focused signal on wrapper-level emission rather than end-to-end SARIF generation.
