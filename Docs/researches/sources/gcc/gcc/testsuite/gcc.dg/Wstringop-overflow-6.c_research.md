# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-6.c

## Purpose
PR tree-optimization/85259 - Missing -Wstringop-overflow= since r256683 It exercises string built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `bos1`, `object_size`, `strcat`, `__strcat_chk`, `strcpy`, `__strcpy_chk`, `test_strcpy_strcat_1`, `test_strcpy_strcat_2`, `test_strcpy_strcat_3`, `test_strcpy_strcat_4`, `test_strcpy_strcat_5`, `test_strcpy_strcat_6`
- Local test entry points: `test_strcpy_strcat_1`, `test_strcpy_strcat_2`, `test_strcpy_strcat_3`, `test_strcpy_strcat_4`, `test_strcpy_strcat_5`, `test_strcpy_strcat_6`, `test_strcpy_strcat_7`, `test_strcpy_strcat_8`

## Control Flow
- Each function is a minimal straight-line harness ending at the built-in or assignment that should warn, should not warn, or should emit notes.
- DejaGnu annotations encode the oracle inline, combining `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `strcat`, `strcpy`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wstringop-overflow -ftrack-macro-expansion=0`.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wstringop-overflow -ftrack-macro-expansion=0` in the file header.
- Diagnostic signal: 8 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `test_strcpy_strcat_1`, `test_strcpy_strcat_2`, `test_strcpy_strcat_3`, `test_strcpy_strcat_4`, `test_strcpy_strcat_5`, `test_strcpy_strcat_6`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
