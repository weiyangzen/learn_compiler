# Research: sources/gcc/gcc/config/rs6000/bmiintrin.h

## Purpose
This header implements a subset of Intel BMI1 intrinsics for PowerPC as a source-compatibility layer aimed at porting x86_64 code to `powerpc64le`.

## Important APIs/Data Structures
- Direct inclusion is blocked unless `_X86GPRINTRIN_H_INCLUDED` is already set.
- Public inline functions cover BMI1 operations such as `__tzcnt_u16`, `__andn_u32`, `_bextr_u32`, `__bextr_u32`, `__blsi_u32`, `__blsmsk_u32`, `__blsr_u32`, and `__tzcnt_u32`.
- On `__PPC64__`, matching 64-bit forms are provided: `__andn_u64`, `_bextr_u64`, `__bextr_u64`, `__blsi_u64`, `__blsmsk_u64`, `__blsr_u64`, and `__tzcnt_u64`.
- Many public spellings are simple wrappers around a shared implementation, preserving Intel and Microsoft naming conventions.

## Control Flow
The functions are almost entirely straight-line bit arithmetic. The only noteworthy branching is compile-time gating of the 64-bit forms under `__PPC64__`. Runtime behavior is deterministic and built from C operators plus `__builtin_ctz`/`__builtin_ctzll`.

## Dependencies
- `<x86gprintrin.h>` as the required umbrella include.
- Power 64-bit compilation for the 64-bit API surface.
- GCC builtins `__builtin_ctz` and `__builtin_ctzll`.

## Integration Points
Like `bmi2intrin.h`, this header sits in GCC's x86-compatibility include stack for RS/6000. User code includes the x86 umbrella header and gets these implementations transparently when targeting Power.

## Risks
- The functions mimic x86 source APIs but not necessarily x86 instruction-level edge semantics in every corner case.
- Count-trailing-zero builtins are undefined for zero in standard GCC builtin semantics, so callers that rely on x86 instruction behavior for zero need careful auditing.
- Wrapper duplication means API consistency depends on keeping all alias forms synchronized.

## Test/Build Signals
Useful signals are successful inclusion via the umbrella header, correct gating of 64-bit forms, and unit tests confirming bit extraction, bit clearing, and tzcnt-style results match the intended compatibility contract.
