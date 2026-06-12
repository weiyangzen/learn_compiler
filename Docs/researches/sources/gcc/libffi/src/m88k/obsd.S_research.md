# Research: sources/gcc/libffi/src/m88k/obsd.S

## Purpose
Provides OpenBSD/m88k assembly glue for cache flushing, outbound calls, normal closures, and memory-return struct closures.

## Important APIs/data structures
- `ffi_cacheflush_OBSD`: kernel trap wrapper for instruction-cache synchronization.
- `ffi_call_OBSD`: prepares register/stack argument transfer and stores integer or doubleword returns.
- `ffi_closure_OBSD` and `ffi_closure_struct_OBSD`: spill incoming state and call `ffi_closure_OBSD_inner`.

## Control flow
`ffi_call_OBSD` allocates room for saved registers plus stack arguments, calls `ffi_prep_args`, reloads up to eight argument registers, invokes the target, and writes back returns based on `CIF_FLAGS_INT` or `CIF_FLAGS_DINT`. `ffi_closure_OBSD` saves incoming argument registers and a temporary return area, calls the C closure helper, then reloads the proper return registers. `ffi_closure_struct_OBSD` differs only by using the caller-provided struct-return address instead of a local result buffer.

## Dependencies
Includes `fficonfig.h` and `ffi.h`. Uses flag meanings and closure helper functions defined in `sources/gcc/libffi/src/m88k/ffi.c`.

## Integration points
This file is the execution backend for the OpenBSD/m88k C code. Cache flushing also supports trampoline setup from `ffi_prep_closure_loc`.

## Risks
The file assumes OpenBSD trap numbers and register conventions. Return handling only distinguishes one-word and two-word cases, so any richer flag contract would require coordinated C changes.

## Test/build signals
Requires m88k assembler support and a working cache-flush trap. Good validation includes trampoline creation, large-argument calls, and struct-return closures.
