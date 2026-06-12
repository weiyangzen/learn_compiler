# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/perm.c

## Purpose
This file tests `vec_perm` across byte, halfword, word, signed, unsigned, and float vector types. It verifies that permutation control vectors select bytes from the two source operands in the expected order.

## Important APIs/data structures
- `vec_perm` is exercised with `vector unsigned char`, `vector signed char`, `vector unsigned short`, `vector signed short`, `vector unsigned int`, `vector signed int`, and `vector float`.
- Control vectors such as `vucp`, `vusp`, and `vuip` encode explicit byte-selection maps.
- Expected result vectors model the interleaved/reversed layout that should emerge from the permutation.
- `harness.h` again contributes `check(...)`.

## Control flow
- `test()` builds source and control vectors.
- Each type family runs one `vec_perm` call.
- The outputs are validated with `vec_all_eq`.
- A pass means every lane ordering matches the control mask semantics.

## Dependencies
- VMX builtin support for `vec_perm`.
- `vec_all_eq` comparisons supplied by the vector runtime environment and the local test harness.

## Integration points
- Directly exercises byte-level permutation lowering, which is central to many higher-level vector idioms and target combine patterns.
- Because the same semantic operation is instantiated over multiple vector element types, the test also covers overload resolution.

## Risks
- The expected values are byte-layout sensitive; an endian-related mistake in the builtin or headers could surface here.
- The test is narrow to one permutation shape per type, so it catches representative, not exhaustive, selector patterns.

## Test/build signals
- Harness-based runtime vector equality checks.
- No special `dg-options`; the core success criterion is exact equality after `vec_perm`.
