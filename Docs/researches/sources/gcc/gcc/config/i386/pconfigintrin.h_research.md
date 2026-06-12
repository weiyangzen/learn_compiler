# Research: sources/gcc/gcc/config/i386/pconfigintrin.h

## Purpose
This header exposes the `PCONFIG` instruction through a higher-level `_pconfig_u32` helper. It is an implementation header included via `x86gprintrin.h`.

## Important APIs/Data Structures
The main public API is `_pconfig_u32`. Internally the header defines two assembly macros, `__pconfig_b` and `__pconfig_generic`, plus a local enum with `__PCONFIG_KEY_PROGRAM = 0x01` to special-case one leaf.

## Control Flow
After direct-inclusion checks and optional `#pragma GCC target("pconfig")`, `_pconfig_u32` decides at compile time whether the leaf argument is constant using `__builtin_constant_p`. Constant leaf `__PCONFIG_KEY_PROGRAM` uses the lighter `b`-only asm form, while other leaves fall back to the generic four-register form.

## Dependencies
It depends on `x86gprintrin.h`, target macro `__PCONFIG__`, inline assembly support, and `size_t`. Unlike many intrinsic headers, it does not wrap a single builtin but emits the instruction directly with explicit register constraints.

## Integration Points
This file sits in the scalar x86 intrinsic family but is unusual because it implements its own asm protocol rather than delegating everything to builtins. It exposes a more user-friendly C API while preserving leaf-specific register behavior.

## Risks
The inline assembly constraints are delicate; a register-clobber or operand mistake would silently miscompile security-sensitive configuration operations. The `__builtin_constant_p` split also means optimized and unoptimized compilation paths can differ in generated code shape.

## Test/Build Signals
Compile tests should validate constant versus non-constant leaf expansion and direct-inclusion diagnostics. Assembly-output checks are more useful than pure runtime tests here because they confirm the intended register protocol.
