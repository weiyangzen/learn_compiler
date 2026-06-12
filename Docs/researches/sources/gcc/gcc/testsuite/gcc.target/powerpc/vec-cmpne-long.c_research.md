# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-cmpne-long.c

## Purpose
Acts as a vector compare-not-equal regression test for `vec-cmpne-long.c`, with the source comment emphasizing: Test that the vec_cmpne builtin works as expected for long long.

## Important APIs/Data Structures
Key builtins/intrinsics: `vec_cmpne`, `vec_cmpeq`. Defined entry points/helpers: `sizeof`, `main`. Important macros/templates: `N`, `define_test_functions`, `execute_test_functions`. Notable file-scope data: `result_eq_##NAME[i] = tmp_##NAME[0]; \` `result_eq_##NAME[i+1] = tmp_##NAME[1]; \` `result_ne_##NAME[i] = tmp_##NAME[0]; \` `result_ne_##NAME[i+1] = tmp_##NAME[1]; \`. Headers directly named by the file: `altivec.h`.

## Control Flow
Macro-expanded helper functions drive the test: initialization fills arrays, vector loops apply the builtin across many elements, and verification walks the results for exact equality.

## Dependencies
Source-level dependencies come from `altivec.h`. DejaGnu directives constrain execution/compilation via `dg-options "-mdejagnu-cpu=power8 -mvsx -O3" `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate. Runtime variants integrate with the DejaGnu executor through `abort()`, turning any semantic mismatch into a test failure.

## Risks
The test assumes specific vector alignment, so backend or harness changes that alter alignment-sensitive lowering could cause false negatives or expose latent bugs. Runtime checks usually compare exact lane values, so endianness, vector ABI, or builtin semantics changes surface immediately.

## Test/Build Signals
Key build flags come from `dg-options "-mdejagnu-cpu=power8 -mvsx -O3" `. Success at runtime means the process returns normally without hitting `abort()`.
