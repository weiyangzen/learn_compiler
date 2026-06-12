# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/gcc-bug-6.c

## Purpose
- Stresses the PowerPC vector calling convention with fifteen `vector float` arguments and three extra vector arguments followed by a trailing `int`.
- The regression target is parameter classification, register assignment, and call expansion for long vector-heavy call sites.

## Important APIs and Data Structures
- The central API is a single prototype `valuen014(...)` with many vector formal parameters.
- The caller constructs every argument as a vector compound literal, forcing the front end to build and pass many temporary vector values.

## Control Flow
- The file contains a stub callee and one caller function `f()`.
- Inside `f()`, the entire control flow is a single large call expression that materializes many vector literals in order and passes them through the VMX ABI boundary.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- These files integrate with vector argument passing, temporary vector literal materialization, and call lowering under high register pressure.
- They are useful companion regressions to smaller ABI tests like `bug-2.c` and `bug-3.c`, which validate values at runtime for shorter mixed signatures.

## Risks
- The callee bodies are empty, so no value semantics are checked after the call is formed.
- Coverage is intentionally narrow and centered on one long signature shape per file.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- Each source is explicitly marked `dg-do compile`, so success means the large call shape is accepted and lowered.
- GCC testsuite directives mark this translation unit as a compile-only regression.
