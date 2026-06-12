# Research: sources/gcc/libffi/src/alpha/ffi.c

## Purpose
This file implements libffi's Alpha/OSF ABI backend in C. It computes call frame sizing and return flags, marshals arguments into the OSF register/stack layout, constructs Alpha closure trampolines, and reconstructs callback arguments for closures.

## Important APIs/Data Structures
Important routines are `ffi_prep_cif_machdep`, `ffi_call_int`, `ffi_call`, `ffi_call_go`, `ffi_prep_closure_loc`, `ffi_prep_go_closure`, and `ffi_closure_osf_inner`. Important helpers are `lds`, `sts`, and `extend_basic_type`. The central state is `cif->flags`, which encodes Alpha store/load behavior using the `ALPHA_*` constants from `internal.h`.

## Control Flow
`ffi_prep_cif_machdep` walks argument types to compute the outbound stack area, then encodes the return convention into `cif->flags`, including hidden-structure-return handling. `ffi_call_int` allocates the argument block, inserts a hidden return pointer when needed, serializes each argument according to its ABI class, then calls `ffi_call_osf` in assembly. Closure preparation writes a small trampoline into `closure->tramp`, flushes the I-cache, and stores callback metadata; when invoked, `ffi_closure_osf_inner` rebuilds `avalue[]`, performs float register-to-memory conversion where necessary, and returns load-code bits that the assembly epilogue uses to publish the result.

## Dependencies
It depends on `ffi.h`, `ffi_common.h`, `internal.h`, and the Alpha assembly helper `osf.S`. Long-double handling also depends on whether the compiler exposes true 128-bit long double.

## Integration Points
This file shares the `ALPHA_FLAGS` encoding with `internal.h` and relies on `osf.S` to execute calls and closure entry/exit. `ffitarget.h` supplies the public ABI enumeration and closure capability flags used by callers.

## Risks
The backend contains several Alpha-specific quirks: float values are widened in registers, some complex types are returned in registers while others spill to memory, and hidden structure-return pointers alter argument numbering. Those conventions are compactly encoded, so a small classification mistake can break many call shapes.

## Test/Build Signals
Good signals are successful Alpha assembly/C linking and tests covering float, double, long double, complex, small integer, and structure returns. Closure tests are important because the trampoline is emitted as raw instructions and explicitly flushed from the I-cache.
