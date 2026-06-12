# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-perm-ctor.h

## Purpose
This header supplies the concrete permutation helpers used by the `vec-perm-ctor` tests. Each helper constructs vectors from scalar constructor syntax or constants, permutes them with `vec_perm`, and returns the result so the tests can prove that GCC optimizes away redundant permutes rather than materializing unnecessary view conversions.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_perm`.
- Top-level entry points: `__attribute__`.
- Local typedefs and vector aliases: `typedef vector unsigned long long v2du;`; `typedef vector signed long long v2di;`; `typedef vector unsigned int v4su;`; `typedef vector signed int v4si;`; `typedef vector unsigned short v8hu;`; `typedef vector signed short v8hi;`.
- Global/static data used by the test: `typedef vector unsigned long long v2du;`; `typedef vector signed long long v2di;`; `typedef vector unsigned int v4su;`; `typedef vector signed int v4si;`; `typedef vector unsigned short v8hu;`; `typedef vector signed short v8hi;`.

## Control Flow
Each helper function builds one or two constructor vectors, prepares a byte permutation mask, and returns the `vec_perm` result after casting through a byte-vector type. No runtime driver exists in the header itself; the surrounding `.c` files either compile these helpers for optimization checks or call them from `main` for semantic verification.

## Dependencies
- Headers included directly by this file: `altivec.h`.
- The file depends on a sibling helper header to contribute most of the function bodies seen by GCC during compilation.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The permutation tests are split across a helper header and driver files so the same helper bodies can be checked both semantically and in optimized dumps. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
Because shared headers hide most of the behavior, a local change can silently affect many sibling tests at once.

## Test/Build Signals
- No DejaGNU directives were parsed from the file.
