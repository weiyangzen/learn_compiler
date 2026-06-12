# Research: sources/gcc/libffi/src/x86/internal.h

## Purpose
This internal header defines the compact return-code encoding and static-trampoline sizing constants used by the 32-bit x86 libffi backend. It is a shared contract between `x86/ffi.c` and `x86/sysv*.S`.

## Important APIs/data structures
- Return kind constants: `X86_RET_FLOAT`, `X86_RET_DOUBLE`, `X86_RET_LDOUBLE`, `X86_RET_INT32`, `X86_RET_INT64`, `X86_RET_STRUCTPOP`, `X86_RET_STRUCTARG`, and small-struct forms.
- Bitfield helpers: `X86_RET_TYPE_MASK` and `X86_RET_POP_SHIFT`.
- Register index constants: `R_EAX`, `R_EDX`, and `R_ECX`.
- `HAVE_FASTCALL` abstraction for PCC versus other compilers.
- Static trampoline constants: `X86_TRAMP_MAP_SHIFT`, `X86_TRAMP_MAP_SIZE`, and `X86_TRAMP_SIZE`.

## Control flow
No runtime control flow exists. The macros define the meaning of the integer flag words produced by `ffi_prep_cif_machdep` and returned by `ffi_closure_inner`.

## Dependencies
- Included by `x86/ffi.c` and `x86/sysv.S`/`x86/sysv_intel.S`.
- Depends on `ENDBR_PRESENT` when static trampolines are enabled, because CET changes the per-trampoline code size.

## Integration points
The assembly jump tables in `sysv.S` index directly by these return constants. The closure path also encodes a stack-pop count into higher bits using `X86_RET_POP_SHIFT`, so both C and assembly must interpret the same bit layout.

## Risks
Any renumbering breaks jump-table dispatch immediately. The static trampoline size values are also structural: `tramp.c` uses them to compute mapping geometry, and the assembly trampoline table is assembled to exactly that stride.

## Test/build signals
The header is validated indirectly by successful x86 call/closure tests and by correct static trampoline mapping on CET and non-CET builds. Mismatches tend to fail catastrophically rather than subtly because they corrupt jump-table indexing.
