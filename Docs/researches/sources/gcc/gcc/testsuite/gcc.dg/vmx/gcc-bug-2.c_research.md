# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/gcc-bug-2.c

## Purpose
- Checks that GCC accepts a local aggregate whose layout includes a nested vector field and that the aggregate can be addressed and passed to another function.
- The specific regression case allocates an uninitialized `n_b` aggregate containing a nested vector member and passes its address to an extern function.

## Important APIs and Data Structures
- Data structures `n_a` and `n_b` embed `vector float` inside nested structs.
- The only integration API is the extern sink `f(n_b *)`.

## Control Flow
- Function `initn_b` creates a local `n_b` object and hands its address to `f`, without any local initialization.
- There is no branching or arithmetic; the stress is on type layout, temporary construction, and argument passing.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- These files integrate with struct layout, stack allocation, and address passing for aggregates that contain vector members.
- They are classic VMX ABI regression seeds rather than functional application code.

## Risks
- Because the sink is external and there is no runtime checker, the source only proves the compiler can represent and pass the aggregate shape.
- Subtle layout mismatches would need a companion runtime verifier to be caught.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- Each file carries `dg-do compile`, so aggregate acceptance is the expected outcome.
- GCC testsuite directives mark this translation unit as a compile-only regression.
