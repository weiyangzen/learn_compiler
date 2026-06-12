# Research: sources/gcc/gcc/testsuite/jit.dg/test-cold-attribute.c

## Purpose
This compile-only testcase verifies that libgccjit can mark a function as `cold` and emit optimized assembler under a size-oriented option set.

## Important APIs/Data Structures
- Custom `set_options` adds command-line option `-Oz`.
- Creates exported function `t()` returning `-1`.
- Applies `gcc_jit_function_add_attribute(func_t, GCC_JIT_FN_ATTRIBUTE_COLD)`.
- Dejagnu checks both file creation and an assembler pattern.

## Control Flow
- `create_code` builds a single-block function with one constant return.
- The harness compiles to assembler only.
- Post-build checks inspect the generated output rather than executing code.

## Dependencies
- Depends on libgccjit attribute support, command-line option forwarding, and `harness.h`.
- Marked `dg-do compile` on x86-64.

## Integration Points
- Validates attribute propagation into backend code generation under non-default optimization settings.
- Shows that tests needing special context options can override harness defaults cleanly.

## Risks
- Cold-function codegen and exact assembly patterns can vary with backend tuning.
- Because verification is textual, semantically equivalent output changes may require regex updates.

## Test/Build Signals
- Success means assembler output is produced and matches the expected pattern while honoring the cold attribute path.
- No runtime execution is involved.
