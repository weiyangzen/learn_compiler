# Research: sources/gcc/libffi/testsuite/libffi.bhaible/test-call.c

## Purpose
Large direct-vs-`ffi_call` conformance driver for ABI edge cases. It calls the same catalog of functions natively and through libffi, then checks that traces and return values match exactly.

## Important APIs/Data Structures
- Includes `testcases.c`, which supplies the function catalog, global test values, and trace formatting.
- Local wrappers `FFI_PREP_CIF`, `FFI_PREP_CIF_NOARGS`, and `FFI_CALL` compress libffi setup and invocation.
- `clear_traces()` burns register state through dummy integer/float/double/struct-return calls before each `ffi_call`.
- Under `DGTEST`, `_fprintf` buffers and compares paired outputs so `exit(1)` becomes a hard test failure.

## Control Flow
- Initializes a synthetic `ffi_type_char` and `out = stdout`.
- Runs groups of tests such as void, integer, floating-point, pointer, mixed-signature, structure-return, and register-spill cases.
- Each case follows a pattern: direct call prints a trace and produces a result, `clear_traces()` runs, `ffi_prep_cif` builds the signature, `ffi_call` invokes the same function, and the second trace/result is compared against the first.

## Dependencies
- libffi core APIs: `ffi_cif`, `ffi_type`, `ffi_prep_cif`, `ffi_call`.
- `alignof.h` and the extensive fixtures in `testcases.c`.
- Standard I/O and varargs for the local comparison shim.

## Integration Points
- Works with the standalone `libffi.bhaible/Makefile` and also ships through the main testsuite `EXTRA_DIST`.
- Exercises signatures that are deliberately awkward for many ABIs, including struct passing, long long, mixed register/stack pressure, and small-struct returns.
- The `DGTEST` sections let the file participate in the DejaGnu harness one numbered subtest at a time.

## Risks
- The file is macro-heavy and depends on exact stdout ordering.
- False positives are possible without `clear_traces()`, which is why the file explicitly flushes possible register residue between the native and ffi-mediated calls.
- Some constructs are conditionally skipped because libffi does not model arrays inside structs.

## Test/Build Signals
- The `dg-do run` marker shows it is intended for execution, not just compilation.
- Exact trace equality is the primary oracle, not just return-value comparison.
- The numbered `DGTEST` gating reveals that the same source can be split into subcases by the surrounding harness.
