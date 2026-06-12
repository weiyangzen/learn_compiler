# Research: sources/gcc/gcc/testsuite/c-c++-common/strub-defer-O3.c

## Purpose
- Exercises runtime behavior under the GCC testsuite harness.
- The file targets stack scrubbing (`strub`) semantics, usually by checking expansion, call shape, attribute propagation, or unsupported cases.

## Important APIs/Data Structures
- Locally defined functions: `__attribute__`, `main`.
- Preprocessor macros: `EXPECT_DEFERRAL`, `PAD`.
- Compiler builtins exercised directly: `__builtin_stack_address`, `__builtin_strcpy`, `__builtin_expect`, `__builtin_abort`, `__builtin_exit`.
- Attributes appear in the source, including `__always_inline__, __strub__ ("callable"`, `__strub__ ("callable"`, `__strub__ ("at-calls"), __noinline__, __noclone__`, `__strub__ ("at-calls"`, `__strub__ ("internal"`.
- Inline or top-level low-level constructs appear via `asm`.

## Control Flow
- Local function flow summary: `__attribute__`: if x2; calls `__strub__`, `leak_string`, `callable`. `__attribute__`: if x3; for x2; aborts on mismatch; calls `__strub__`, `look_for_string`, `__builtin_stack_address`. `__attribute__`: calls `__strub__`, `at_calls`, `leak_string`. `__attribute__`: if x1; while x1; aborts on mismatch; calls `__strub__`, `deferred_at_calls`, `look_for_string`. `__attribute__`: if x1; while x1; aborts on mismatch; calls `__strub__`, `deferred_internal`, `look_for_string`. `main`: if x3; for x2; while x2; aborts on mismatch; terminates via `exit`; calls `look_for_string`, `deferred_at_calls`, `__builtin_abort`.

## Dependencies
- Target/harness gating appears via directives such as `dg-require-effective-target strub`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do run`; `dg-options "-fstrub=strict -O3"`; `dg-require-effective-target strub`.

## Risks
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `run`.
- Option signals: `dg-options "-fstrub=strict -O3"`.
- Environment gating: `dg-require-effective-target strub`.
