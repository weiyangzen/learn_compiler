# Research: sources/gcc/libgcc/config/cris/umulsidi3.S

## Purpose
This assembly file implements CRIS unsigned 32x32 to 64-bit multiplication. It is derived from the 32-bit multiply helper but keeps the high half of the product and adds value-based shortcuts for common zero-extended operand patterns.

## Important APIs/Data Structures
Assembly/global entry points: SYM(__umulsidi3). Notable macros/constants: L(x), CONCAT1(a,, CONCAT2(a,.

## Control Flow
The routine again chooses a fast path based on architecture version and operand widths. The generic path forms the four 16-bit partial products with `mstep` sequences, keeps both low and high halves of the product, and carefully propagates carries while combining `(a*d + b*c) << 16`, `b*d`, and `a*c`.

## Dependencies
The file is largely self-contained and depends mainly on the target assembler/compiler, the libgcc build macros that select it, and the target ABI itself.

## Integration Points
Its main integration point is the target libgcc archive/shared library, where the backend, linker, or startup sequence expects the named symbol or section fragment to exist.

## Risks
Handwritten assembly is tightly coupled to calling convention, register allocation rules, and instruction semantics; silent ABI drift would break it badly. Arithmetic helpers must handle divide-by-zero policy, sign restoration, and top-bit overflow cases exactly as the backend expects, or generated code will misbehave on edge inputs.

## Test/Build Signals
There is no local self-test in the file; confidence comes from successful target-specific libgcc builds and whichever GCC runtime tests exercise the exported helper symbol(s).
