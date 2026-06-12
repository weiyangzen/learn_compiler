# Research: sources/gcc/gcc/testsuite/jit.dg/test-long-string-literal.c
## Purpose
Validates that `gcc_jit_context_new_string_literal` accepts and preserves string literals longer than 200 characters.

## Important APIs/Data Structures
The main data structure is host constant `very_long_string`. The JIT path uses `gcc_jit_context_new_string_literal`, an exported function returning `const char *`, and a single return block.

## Control Flow
`create_code` asserts that the host literal exceeds the historical threshold, constructs `test_long_string_literal`, and returns the literal directly. `verify_code` resolves the generated symbol, calls it, and compares the returned string with `strcmp`.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, `assert.h`, `string.h`, and standard I/O headers.

## Integration Points
This targets constant-data emission and symbol materialization rather than control flow. It is effectively a regression test for a previous literal-length limitation.

## Risks
Long literals can hit internal buffering, escaping, or truncation bugs. Because the result is a pointer to constant data, incorrect section placement or null termination would also be exposed.

## Test/Build Signals
The test asserts the precondition on source length and then performs a full runtime string comparison on the returned pointer.
