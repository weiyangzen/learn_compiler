# Research: sources/gcc/libffi/src/ia64/ffi.c

## Purpose
Implements the IA-64 libffi port, including argument register/stack packing, homogeneous floating aggregate classification, variadic bookkeeping, closure descriptor setup, and closure argument decoding.

## Important APIs/data structures
- `PTR64`, `fpreg`, and `struct ia64_args`: model IA-64 pointer extension, floating spill format, and the mixed FP/GP register save area seen by assembly.
- `hfa_type_size`, `hfa_type_load`, `hfa_type_store`, `hfa_element_type`: classify and marshal IA-64 homogeneous floating aggregates.
- `ffi_prep_cif_machdep_core`, `ffi_prep_cif_machdep`, `ffi_prep_cif_machdep_var`: set `cif->flags`, enlarge `cif->bytes`, and store `nfixedargs`.
- `ffi_call(...)`: builds `struct ia64_args` and invokes `ffi_call_unix`.
- `ffi_prep_closure_loc(...)` and `ffi_closure_unix_inner(...)`: construct IA-64 function descriptors and decode closure arguments/returns.

## Control flow
Preparation starts in `ffi_prep_cif_machdep_core`, which extends the generic frame size with IA-64 register-save requirements and classifies returns as plain scalars, small structs, or HFAs. `ffi_call` then fills GP and FP slots according to ABI rules, including long-double alignment and variadic named-argument behavior, before transferring control to `ffi_call_unix`. Closures reverse that process in `ffi_closure_unix_inner`: they reconstruct `avalue`, recover hidden struct-return pointers when needed, dispatch to `closure->fun`, and then write back either register-return or memory-return results.

## Dependencies
Depends on `ffi.h`, `ffi_common.h`, `ia64_flags.h`, `float.h`, inline IA-64 `stf.spill`/`ldf.fill` instructions, and external assembly entry points `ffi_call_unix` and `ffi_closure_unix`.

## Integration points
Works with `sources/gcc/libffi/src/ia64/unix.S` for actual register transfer and return-value dispatch, and with `sources/gcc/libffi/src/ia64/ffitarget.h` for ABI/variadic declarations. The low-byte flag encoding must stay synchronized with `ia64_flags.h` and the assembly dispatch tables.

## Risks
The HFA logic is subtle and platform-dependent, especially around `long double` precision differences and ILP32 pointer extension. Struct layout and variadic named-argument handling can easily regress if the compiler ABI changes. Closure support also relies on IA-64 function descriptors, not raw code pointers, so descriptor corruption is fatal.

## Test/build signals
`FFI_ASSERT` and `abort()` catch unsupported type paths. Successful builds require IA-64 compiler support for spill/fill instructions and descriptor-style function pointers. There are no embedded tests; reliability depends on architecture-specific libffi call, varargs, and closure regression suites.
