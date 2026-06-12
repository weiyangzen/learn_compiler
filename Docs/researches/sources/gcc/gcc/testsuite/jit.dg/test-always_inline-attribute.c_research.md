# Research: sources/gcc/gcc/testsuite/jit.dg/test-always_inline-attribute.c

## Purpose
This compile-only testcase verifies that libgccjit can mark an internal helper as `inline` plus `always_inline`, causing it to disappear as a standalone function in the emitted assembler while an unmarked sibling remains.

## Important APIs/Data Structures
- Custom `set_options` forces optimization level `-O0` to make inlining behavior explicit under the tested attribute.
- Helper `create_function` builds pointer-checking functions `removed` and `not_removed`.
- Attributes `GCC_JIT_FN_ATTRIBUTE_INLINE` and `GCC_JIT_FN_ATTRIBUTE_ALWAYS_INLINE` are attached to `removed`.
- Exported `foo` calls both helpers with `NULL` and returns the sum.

## Control Flow
- `create_code` builds two internal helpers with identical logic and one exported caller.
- The harness compiles to assembler.
- Dejagnu checks that `removed` lacks a function label/type entry while `not_removed` and `foo` remain present.

## Dependencies
- Depends on libgccjit function-attribute support and `harness.h` file-output mode.
- Target-restricted to x86-64 in the test header.

## Integration Points
- Validates attribute-driven optimization behavior at the boundary between frontend IR and backend inlining.
- Uses a controlled A/B setup inside one file, which isolates the attribute as the only intended difference.

## Risks
- Inlining decisions can be backend-sensitive; this test relies on exact symbol-emission effects.
- For Darwin and non-Darwin targets, separate assembler regexes are needed, showing platform-specific output conventions.

## Test/Build Signals
- Success means the output file exists and shows `removed` has been fully inlined away while `not_removed` remains materialized.
- No runtime execution is needed because symbol presence in assembly is the point.
