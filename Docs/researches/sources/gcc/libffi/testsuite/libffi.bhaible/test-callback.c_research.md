# Research: sources/gcc/libffi/testsuite/libffi.bhaible/test-callback.c

## Purpose
Closure-side counterpart to `test-call.c`. It validates that `ffi_prep_closure_loc` can synthesize callbacks whose observable behavior matches the direct C implementations from `testcases.c`.

## Important APIs/Data Structures
- One simulator function per tested signature, for example `i_i_simulator`, `f_f24_simulator`, `S16_v_simulator`, and `d_l7d_simulator`.
- Closure helpers `ALLOC_CALLBACK`, `PREP_CALLBACK`, and `FREE_CALLBACK` wrap `ffi_closure_alloc`, `ffi_prep_closure_loc`, and `ffi_closure_free`.
- Uses `callback_code` for executable entry and `callback_writable` for the writable closure memory.
- Reuses `clear_traces()` and the `DGTEST` buffered-`fprintf` logic from the call-side harness.

## Control Flow
- `main()` allocates a closure, builds an `ffi_cif` for one signature, binds the corresponding simulator and original function pointer as `data`, calls the generated entry point, then frees the closure.
- Each simulator unmarshals libffi callback arguments from `void **args`, calls the original C function, and writes the result back through `retp`.
- The test families mirror the direct-call harness: void, integer, floating-point, pointer, mixed, struct return, and register-pressure cases.

## Dependencies
- libffi closure APIs in addition to the normal `ffi_cif`/`ffi_type` setup.
- `testcases.c` for the actual target functions and shared fixtures.
- Executable memory support for closure allocation.

## Integration Points
- Designed to be paired with `libffi.bhaible/Makefile` output comparison.
- Uses the original function pointer as closure `data`, so each simulator is a generic bridge rather than a test-specific hand-written callback body.
- Mirrors the DejaGnu `DGTEST` slicing used in the call harness.

## Risks
- Closure tests are more platform-sensitive because they depend on executable trampolines and callback ABI correctness.
- The file carries compiler-specific workarounds, including comments about a SunPRO miscompile around `X_BcdB`.
- Like the call harness, it relies on exact trace ordering and shared global state.

## Test/Build Signals
- `ffi_closure_alloc` and `ffi_prep_closure_loc` failures abort immediately, so unsupported closure platforms fail fast.
- Exact output duplication between direct and closure-mediated calls is the core correctness signal.
- The high simulator count shows this file is meant as broad callback ABI coverage, not a single regression test.
