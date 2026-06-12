# Research: sources/gcc/libffi/src/wasm/ffi.c

## Purpose
This file implements the wasm/Emscripten libffi backend by bridging between C data structures and JavaScript wrappers generated with `EM_JS`. It covers call setup, variadic handling, closure allocation, closure preparation, and JS-to-wasm / wasm-to-JS marshaling for both wasm32 and wasm64 Emscripten ABIs.

## Important APIs/data structures
- C entrypoints: `ffi_prep_cif_machdep`, `ffi_prep_cif_machdep_var`, `ffi_call`, `ffi_closure_alloc`, `ffi_closure_free`, `ffi_prep_closure_loc`.
- JS helpers generated with `EM_JS`: `unbox_small_structs`, `ffi_call_js`, `ffi_closure_alloc_js`, `ffi_closure_free_js`, `ffi_prep_closure_loc_js`.
- Layout macros such as `CIF__*`, `FFI_TYPE__*`, and `CLOSURE__*` encode the in-memory shape of `ffi_cif`, `ffi_type`, and `ffi_closure`.
- `VARARGS_FLAG`, `MAX_ARGS`, `DEC_PTR`, and `ENC_PTR` capture wasm/Emscripten-specific calling constraints.

## Control flow
- `ffi_prep_cif_machdep` validates that the ABI is the Emscripten one, records `nfixedargs`, rejects too many arguments, and rejects complex types.
- `ffi_prep_cif_machdep_var` marks the CIF as variadic and stores the number of fixed arguments.
- `ffi_call` simply forwards to `ffi_call_js`, where most of the logic lives.
- `ffi_call_js` reads the `ffi_cif` and `ffi_type` metadata out of linear memory, unboxes trivial one-field structs, marshals fixed arguments into a JS array, separately builds a varargs stack when needed, invokes the target through the wasm table, and writes the result back into `rvalue`.
- Closure allocation/free manipulate both heap memory and wasm table slots.
- `ffi_prep_closure_loc_js` builds a JS trampoline function with a dynamically synthesized signature, reconstructs `args_ptr` and any by-value struct copies on the stack, invokes the closure callback through the wasm table, and then returns or stores the result based on ABI rules.

## Dependencies
- Includes `ffi.h`, `ffi_common.h`, `stdint.h`, `stdlib.h`, and `emscripten/emscripten.h`.
- Depends heavily on Emscripten runtime helpers such as `getWasmTableEntry`, `setWasmTableEntry`, `getEmptyTableSlot`, `convertJsFunctionToWasm`, heap views, and stack helpers.
- Uses compile-time `_Static_assert` layout checks to ensure the C and JS views of libffi structures stay aligned.

## Integration points
- `wasm/ffitarget.h` defines the Emscripten ABI names, closure support, and extra CIF field `nfixedargs` that this file directly reads.
- Generic libffi callers still use the normal C APIs, but the actual ABI work is delegated into JS because wasm cannot directly synthesize native call stacks in the same way as native ports.
- The testsuite's Emscripten scripts listed in `testsuite/Makefile.am` are a direct build/test integration signal for this backend.

## Risks
- The backend is extremely sensitive to `ffi_cif`, `ffi_type`, and `ffi_closure` memory layout; a struct field shift breaks JS marshaling immediately.
- Complex values are explicitly unsupported and become hard failures.
- The code relies on JS `Number` vs `BigInt` conversions for wasm64 pointer handling; out-of-range pointer representations would fail.
- Variadic support copies "extra nonsense" beyond the true varargs end by design, so correctness depends on downstream consumers respecting the fixed count.

## Test/build signals
- Numerous `_Static_assert` checks make layout drift a compile-time error.
- `MAX_ARGS` and `convertJsFunctionToWasm` reflect Emscripten runtime constraints rather than generic C ABI limits.
- `testsuite/Makefile.am` distributes Emscripten-specific scripts (`build.sh`, `node-tests.sh`, `test_libffi.py`, `build-tests.sh`, `test.html`), indicating dedicated test infrastructure for this backend.
