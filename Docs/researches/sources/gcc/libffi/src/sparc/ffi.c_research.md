# Research: sources/gcc/libffi/src/sparc/ffi.c

## Purpose
This file is the 32-bit SPARC/v8 libffi backend. It classifies return values into SPARC-specific jump-table codes, computes stack usage, prepares outgoing arguments, copies by-value structs when needed, and builds/traverses v8 closure trampolines.

## Important APIs/data structures
- `ffi_prep_cif_machdep`
- `ffi_prep_args_v8`
- `ffi_call`
- `ffi_call_go`
- `ffi_prep_closure_loc`
- `ffi_prep_go_closure`
- `ffi_closure_sparc_inner_v8`
- `ffi_flush_icache`
- Return-class encoding from `sparc/internal.h`.

## Control flow
`ffi_prep_cif_machdep` maps `ffi_type` return kinds to `SPARC_RET_*` codes. Structs and 128-bit long doubles are generally returned via memory with a size mask; complex returns are decomposed by element type into FP, integer-pair, or special compact cases. It then computes `cif->bytes` by summing argument storage, treating structs, long doubles, and some complex values as by-reference, forcing at least six argument words for ABI compliance, adding a reserved struct-return pointer slot, aligning the stack, and finally adding space for the assembly helper's own call frame.

`ffi_prep_args_v8` writes a hidden struct-return pointer into the first slot, then serializes each argument into the outbound area. 64-bit values occupy two words, sub-word integers are widened, and large complex/struct/long-double values are passed by reference. It returns the effective flag word so assembly can choose its return path.

`ffi_call_int` allocates extra result storage when the caller omits a return buffer for by-memory returns, copies struct arguments onto the local stack to preserve by-value semantics, and calls `ffi_call_v8`.

`ffi_prep_closure_loc` writes a four-instruction trampoline that loads the closure pointer and jumps to `ffi_closure_v8`, then flushes the icache. `ffi_closure_sparc_inner_v8` receives the raw v8 argument window in stack form, replaces the hidden struct-return pointer with the caller's address when necessary, reconstructs `avalue` pointers with endianness-aware offsets, invokes the user callback, and returns the original `cif->flags` so assembly can reload the correct return registers.

## Dependencies
- Public headers plus `stdlib.h`.
- Local `internal.h`.
- Assembly partner: `sparc/v8.S`.

## Integration points
- `ffi_call_v8` and `ffi_closure_v8` consume the exact stack layout and flag codes built here.
- `ffi_go_closure_v8` uses the Go closure layout but shares the same inner helper.
- Icache flushing is required for runtime-generated trampolines.

## Risks
- Complex return classification is unusual and partially architecture-specific, so edits can easily miss rare return shapes.
- By-reference argument policy for structs/long doubles must match both call and closure paths.
- The backend depends on the SPARC ABI requirement that six argument words always be reserved, even when unused.

## Test/build signals
- The file explicitly supports Go closures and non-GNU fallback icache flushing.
- Struct-copy logic in `ffi_call_int` indicates by-value aggregate tests are important.
- The use of size masks in `cif->flags` shows that return handling needs more than scalar-type coverage.
