# Research: sources/gcc/libgcc/config/hardfp.c

## Purpose
Acts as a macro-specialized template for many hard-float libgcc helper routines. The build supplies `TYPE`, `FUNC`, and an `OP_*` selector and reuses this file to emit a single arithmetic, comparison, or conversion helper body.

## Important APIs/Data Structures
- Operation selectors such as `OP_add3`, `OP_div3`, `OP_eq2`, `OP_fixsi`, and `OP_truncdf2`.
- Build-provided `TYPE` and `FUNC` macros determine the concrete helper signature and symbol name.
- Comparison helpers rely on return conventions encoded directly in the chosen branch.

## Control Flow
Compilation selects exactly one `#elif` branch, emits the corresponding helper, and rejects unsupported combinations with `#error`.

## Dependencies
Depends entirely on surrounding build machinery to define the operation selector, result type, and symbol name correctly.

## Integration Points
This file is instantiated repeatedly by libgcc build rules to produce families of hard-float helpers without duplicating source code.

## Risks
The biggest risk is macro misuse: a wrong selector or type silently emits a valid but incorrect helper body or ABI signature.

## Test/Build Signals
Build signal is successful repeated instantiation under every expected selector. Runtime signal is narrow but important for compare return conventions and conversion semantics.
