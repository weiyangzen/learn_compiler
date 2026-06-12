# Research: sources/gcc/libffi/src/powerpc/ffi_powerpc.h

## Purpose
This header centralizes PowerPC-specific flag definitions, helper types, and backend function declarations shared across C and assembly portions of the PowerPC `libffi` implementation.

## Important APIs/Data Structures
- Flag bits: `FLAG_RETURNS_SMST`, `FLAG_RETURNS_NOTHING`, `FLAG_RETURNS_FP`, `FLAG_RETURNS_VEC`, `FLAG_RETURNS_64BITS`, `FLAG_RETURNS_128BITS`, `FLAG_ARG_NEEDS_COPY/PSAVE`, `FLAG_FP_ARGUMENTS`, `FLAG_4_GPR_ARGUMENTS`, `FLAG_RETVAL_REFERENCE`, `FLAG_VEC_ARGUMENTS`, `FLAG_COMPAT`
- `ffi_dblfl` union
- `float128` typedef abstraction
- Prototypes for SYSV and LINUX64 call/closure helpers and prep routines

## Control Flow
This file has no executable flow, but its flag bits are part of the runtime protocol between C code and assembly. Several comments explicitly say “the assembly depends on these exact flags,” which makes this header part of the ABI contract inside the backend.

## Dependencies
- Included by PowerPC C sources and effectively mirrored by assembly logic.
- Depends on compiler support macros for `_Float128` / `__float128`.

## Integration Points
- `ffi_darwin.c`, `ffi_linux64.c`, and `ffi.c` all populate and consume these flags.
- Assembly stubs inspect condition-register projections of these bits to choose return handlers.
- Function prototypes declared here connect the generic dispatcher to backend implementations.

## Risks
- Reordering or redefining bits would silently break assembly branching.
- The `float128` abstraction must match the compiler and ABI mode used by `ffi_linux64.c`.

## Test/Build Signals
- This header’s correctness is verified indirectly by all PowerPC call and closure tests.
- The explicit comments about exact flag dependence are a maintenance warning and a strong indicator that paired assembly review is required for any change.
