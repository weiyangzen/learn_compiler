# Research: sources/gcc/libgcc/config/arm/lib1funcs.S

## Purpose
This is the central ARM libgcc assembly source that defines low-level runtime helpers for division, modulo, shifts, count-leading/trailing-zero operations, interworking veneers, cache flushing, divide-by-zero handlers, and the inclusion scaffolding for soft-float implementations. It is effectively the ARM assembly backbone of libgcc.

## Important APIs/data structures
- Macro layer: symbol decoration (`SYM`, `TYPE`, `SIZE`, `LSYM`), return abstractions (`RET`, `RETLDM`), Thumb/ARM portability helpers (`do_it`, `shift1`, `shiftop`), and CFI generators.
- Integer arithmetic exports include `udivsi3`, `divsi3`, `umodsi3`, `modsi3`, `aeabi_uidiv`, `aeabi_idiv`, `aeabi_uidivmod`, `aeabi_idivmod`.
- Divide-by-zero handlers: `aeabi_idiv0`, `aeabi_ldiv0`, or non-EABI `div0`.
- Bit-counting helpers: `clzsi2`, `clzdi2`, `ctzsi2`.
- Interworking veneers: `_call_via_r*`, `_interwork_call_via_r*`, `_arm_return`, `_arm_return_r7`, `_arm_return_r11`.
- Build-time inclusion points: `#include "ieee754-df.S"`, `#include "ieee754-sf.S"`, and BPABI assembly sources.

## Control flow
- The file begins by defining architecture-, ABI-, and assembler-dependent macros so the same body can generate ARM, Thumb1, Thumb2, EABI, ELF, and non-ELF variants.
- Division/modulo helpers select between hardware IDIV instructions, compact Thumb routines, and generic shift/subtract division bodies depending on architecture feature macros.
- EABI `*_divmod` routines either reuse quotient routines then reconstruct remainder, or return quotient and remainder directly on optimized Thumb paths.
- Linux-specific divide-by-zero handlers raise `SIGFPE`; TLS/non-Linux variants simply return via weak handler stubs.
- `clz`/`ctz` helpers use hardware `clz` when available, otherwise table-driven/manual normalization paths.
- Interworking sections build small veneers that branch through registers while preserving correct return mode and, in older mixed ARM/Thumb scenarios, stash return addresses on the stack or frame slots.
- The file ends by textually including the software floating-point and BPABI helper sources so macro definitions and ABI abstractions are shared.

## Dependencies
- Consumes many compile-time macros from the assembler environment: architecture version, Thumb mode, EABI selection, Linux/VxWorks/Symbian switches, and multilib `L_*` selectors.
- Calls external symbols such as `raise` on Linux and may branch to ABI handlers like `__aeabi_idiv0`.
- Serves as the macro/entry scaffolding for `ieee754-df.S`, `ieee754-sf.S`, `bpabi.S`, and `bpabi-v6m.S`.

## Integration points
- Directly linked into libgcc and called by GCC-generated code for integer runtime operations not inlined by the backend.
- Provides mandatory ARM EABI symbol names and behavior for division and other runtime operations.
- Its interworking veneers support mixed ARM/Thumb call patterns emitted by older or compatibility-oriented toolchains.
- The included floating-point sources mean this file is also the integration hub for ARM soft-float symbol generation.

## Risks
- This file is macro-dense and heavily multi-variant; local edits can affect unrelated architectures or ABI combinations.
- Condition-code-sensitive division bodies are fragile and easy to mis-edit.
- Manual CFI emission means unwind metadata can drift from real control flow if prologues/epilogues are changed.
- Platform-specific branches for Linux, Symbian, VxWorks, ELF, and non-ELF increase the risk of untested configuration breakage.

## Test/build signals
- Extensive `#if defined(L_...)` selectors show libgcc’s build system slices this file into many per-routine object variants.
- `.eabi_attribute`, `.note.GNU-stack`, and CFI sections indicate ABI and toolchain conformance is part of the contract.
- Inclusion of `ieee754-*.S` at the end confirms successful assembly depends on this file’s macro environment remaining stable.
