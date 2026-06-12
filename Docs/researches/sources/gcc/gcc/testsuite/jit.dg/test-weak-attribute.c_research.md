# Research: sources/gcc/gcc/testsuite/jit.dg/test-weak-attribute.c
## Purpose
Checks that a generated function marked weak is emitted with the correct assembler directive.

## Important APIs/Data Structures
Creates exported void function `f`, applies `gcc_jit_function_add_attribute(..., GCC_JIT_FN_ATTRIBUTE_WEAK)`, and emits an empty body.

## Control Flow
`create_code` declares `f`, tags it weak, creates a block, and returns void. Validation is assembler-only.

## Dependencies
Depends on `libgccjit.h` and `harness.h`, in compile-to-file mode with `x86_64` coverage.

## Integration Points
This is a function-attribute metadata propagation test from JIT IR to assembler.

## Risks
Weak symbol rendering is object-format-specific. The test uses different expectations for Darwin and non-Darwin output, so backend spelling changes can matter.

## Test/Build Signals
The assembler file must exist and contain either `.weak f` or Darwin’s `.weak_definition _f`, depending on target.
