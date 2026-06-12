# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/gcc-bug-c.c

## Purpose
- Exercises several idiomatic ways of producing zero-valued vectors or simple literals, then assigning them into globals of different VMX families.
- The regression target is frontend acceptance of common zeroing idioms and vector literal assignments.

## Important APIs and Data Structures
- Helpers `s16ss`, `s16s`, `s16x`, and `s16a` use `vec_subs`, `vec_sub`, `vec_xor`, and `vec_andc` to create zero or mask-like results from an uninitialized local vector.
- Globals cover unsigned char, signed short, bool int, float, pixel, and unsigned int vectors.

## Control Flow
- Function `x()` writes fixed vector literals into several globals, while `f()` initializes two unsigned-int vectors with different lane patterns.
- The small helper functions each return a vector result directly, creating multiple zero-idiom forms for the compiler to lower.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- This integrates with intrinsic lowering, vector literal parsing, and global assignment across several VMX element families.
- It complements larger initializer and builtin tests by focusing on compact idiomatic patterns.

## Risks
- The helpers operate on uninitialized locals, so the interesting property is mainly that the zeroing idiom is accepted, not that the pre-optimization source is semantically meaningful on its own.
- There is no runtime check that the emitted zero idioms or literal assignments behave as intended.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- Compilation success under `dg-do compile` is the only in-file signal.
- GCC testsuite directives mark this translation unit as a compile-only regression.
