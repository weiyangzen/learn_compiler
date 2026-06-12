# Research: sources/gcc/libffi/testsuite/libffi.bhaible/Makefile

## Purpose
Standalone makefile for Bruno Haible's compatibility tests. It compiles the direct-call and callback test drivers, captures their traces, and rejects any mismatch between the native and libffi-mediated call paths.

## Important APIs/Data Structures
- Targets: `test-call`, `test-callback`, `check-call`, `check-callback`, `clean`.
- Variables: `CC`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `includedir`, `libdir`.
- Validation pipeline: run test, write output, `uniq -u` the output into `failed-*`, then require the file to be empty.

## Control Flow
- `all` depends on both `check-call` and `check-callback`.
- Each binary is compiled against `-lffi`.
- `check-call` and `check-callback` run the binaries, store stdout, and rely on duplicate adjacent lines in the trace output to prove direct and libffi-generated behavior match exactly.

## Dependencies
- Installed libffi headers and library under the configurable `includedir` and `libdir`.
- The source pair `test-call.c`/`test-callback.c`, which both include `testcases.c`.
- `uniq`, shell `test`, and the host C compiler.

## Integration Points
- This makefile is outside the DejaGnu path and can be run independently for ABI triage.
- The comparison contract depends on the test sources printing a direct-call trace immediately followed by an ffi/closure trace with identical formatting.
- `-Wl,-rpath,$(libdir)` lets local test runs bind to a non-system libffi build.

## Risks
- The `uniq -u` trick only works because outputs are intentionally produced as duplicate adjacent lines.
- It compiles against the installed API surface, so mismatched headers/libs in `includedir` and `libdir` can produce misleading failures.
- There is no architecture-specific skip logic here; unsupported ABI edges fail hard.

## Test/Build Signals
- `failed-call` and `failed-callback` are the main mismatch artifacts.
- Empty `failed-*` files indicate that every paired direct/libffi trace matched.
- `clean` removes binaries, logs, and mismatch files, showing the exact output footprint of the standalone harness.
