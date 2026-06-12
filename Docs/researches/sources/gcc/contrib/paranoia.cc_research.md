# Research: sources/gcc/contrib/paranoia.cc

## Purpose
Ports Kahan's "Paranoia" floating-point diagnostics to GCC's internal `real.cc` implementation so developers can sanity-check GCC software floating-point semantics against the classic numerical test suite.

## Important APIs/Data Structures
The central abstraction is `real_c_float`, a C++ wrapper over `REAL_VALUE_TYPE` that overloads arithmetic, comparison, formatting, and conversions to mimic native floating types through GCC's `real.h` APIs. The templated `Paranoia<FLOAT>` driver runs the large test battery, and helper glue such as `fancy_abort` and `floor_log2_wide` satisfies GCC runtime references.

## Control Flow
Most of the file is the translated Paranoia test logic expressed as template methods over a floating type. `main()` parses flags such as `-g`, `-f`, `-d`, `-l`, and `-p`, selects either a GCC internal real format or native C++ float type, then runs `Paranoia<...>().main()` to print detailed diagnostics. The footer provides minimal GCC hooks expected by linked `real.o` code.

## Dependencies
Depends on many GCC internal headers and generated configuration headers, plus libc math/stdio headers. It is compiled as C++ but includes C-oriented GCC internals under `extern "C"`, with local compatibility hacks like redefining `GTY` and `setjmp`.

## Integration Points
It is a developer-only diagnostic harness for GCC's floating-point library and real-format tables, not part of the normal compiler build. The `-g<FMT>` path directly mutates `real_format_for_mode` to test alternate GCC format descriptions.

## Risks
This is a large, old diagnostic program with substantial global state and custom portability glue, so it is fragile against GCC internal API drift. Its output is verbose and interpretive, and correctness still depends on the faithfulness of the wrapper layer around `REAL_VALUE_TYPE`.

## Test/Build Signals
The file itself is the test executable: successful compilation against GCC internals plus meaningful Paranoia output are the signal. Command-line switches allow comparative runs against native float, double, long double, or specific GCC real formats.
