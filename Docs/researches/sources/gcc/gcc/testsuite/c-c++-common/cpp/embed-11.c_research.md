# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/embed-11.c

## Purpose
This file validates the preprocessor's `#embed` and `__has_embed` implementation, using small fixtures and directive-only compile paths to pin down search, limit, prefix/suffix, and empty-file behavior. Top-of-file commentary says: { dg-do run { target native } } { dg-options "-DMAGNA_CARTA=\"${srcdir}/c-c++-common/cpp/embed-dir/magna-carta.txt\"" } The harness directives request do run { target native, options "-DMAGNA_CARTA=\"${srcdir.

## Important APIs/Data Structures
Primary builtins/operators under test are #embed. Declared test entrypoints include main.

## Control Flow
The test first brings in <stdio.h>, <string.h>, <stdlib.h>, which may seed macros, warnings, or nested fixtures before the main assertions run. Where the case runs, control flows into runtime assertions or abort paths so a miscompile becomes an execution failure instead of a silent preprocess mismatch. Executable logic is concentrated in main, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
Direct include dependencies are <stdio.h>, <string.h>, <stdlib.h>. It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics. Embed cases additionally rely on external fixture bytes under the configured `--embed-dir`, so file contents and search paths are part of the test contract.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Its nearby headers or fixture files are not generic libraries; they are part of the reproducer and must stay in sync with the including test's expectations. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Local fixture coupling is high: renaming headers, changing relative paths, or altering a helper macro can invalidate the reproducer without any compiler regression. It also depends on exact token expansion semantics, making it vulnerable to off-by-one line tracking or remapping changes.

## Test/Build Signals
Primary harness signals are do run { target native, options "-DMAGNA_CARTA=\"${srcdir. Because the file is marked `dg-do run`, both compilation and runtime behavior are part of the expected signal.
