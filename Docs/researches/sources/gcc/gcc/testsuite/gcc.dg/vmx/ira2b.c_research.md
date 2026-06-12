# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/ira2b.c

## Purpose
- Provides a small runtime-verified counterpart to the float path in `ira2.c` by combining `vec_ceil` and `vec_vmaddfp`.
- This keeps a register-allocation-sensitive floating-point sequence but adds a semantic oracle.

## Important APIs and Data Structures
- Helper `f` takes three `vector float` parameters, recomputes `f32c` as `vec_ceil(f32a)`, and returns `vec_vmaddfp(f32a, f32b, f32c)`.
- The result is checked with `vec_all_eq` inside `test()`.

## Control Flow
- Control flow is simple: compute one ceiling vector, one multiply-add result, and compare the returned vector against `{24, 42, 90, 140}`.
- The signature keeps all live values in vector form, which is useful when diagnosing allocator or reload problems.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This integrates with the floating-point subset of the VMX builtin family and with the common runtime harness.
- It is the semantically checked sibling of the compile-only float work inside `ira2.c` and `gcc-bug-b.c`.

## Risks
- The test covers one specific numeric example and only the float path.
- It does not exercise the control or VSCR-related intrinsics that appear in the larger compile-only mixes.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- The expected vector result is explicit, making failures straightforward to interpret.
