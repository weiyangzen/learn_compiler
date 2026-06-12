# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/call-summaries-pr107072.c

## Purpose
This file is a GCC analyzer testsuite input focused on interprocedural call-summary generation and reuse across helper functions and side effects. It encodes the scenario through `string_char_and_length`, `fetch_string_char_advance`, `fetch_string_char_as_multibyte_advance`. The file is mainly a compile/analyze regression probe rather than a warning-heavy negative test.

## Important APIs/Data Structures
Defined functions: `string_char_and_length`, `fetch_string_char_advance`, `fetch_string_char_as_multibyte_advance`. Named data structures/types: `struct Lisp_X`, `typedef ptrdiff_t`, `typedef Lisp_Word`, `typedef Lisp_Object`. Notable called APIs/builtins: `STRING_MULTIBYTE`, `SDATA`, `make_char_multibyte`, `__builtin_unreachable`.

## Control Flow
The scenario is split across 3 defined functions, led by `string_char_and_length`, `fetch_string_char_advance`, `fetch_string_char_as_multibyte_advance`. Control flow uses 6 `if` constructs to force distinct analyzer states.

## Dependencies
Execution context is constrained by directives such as `dg-require-effective-target int32plus`. Build behavior depends on explicit options: `"-fanalyzer-call-summaries --param analyzer-min-snodes-for-call-summary=0 -Wno-analyzer-symbol-too-complex"`.

## Integration Points
The test integrates directly with the GCC testsuite harness through inline expectation comments rather than runtime assertions.

## Risks
Primary regression risk is loss of precision around infinite-loop / complexity, which would show up as missing warnings, changed note paths, or new false positives.

## Test/Build Signals
dg-require-effective-target: `int32plus`. dg-additional-options: `"-fanalyzer-call-summaries --param analyzer-min-snodes-for-call-summary=0 -Wno-analyzer-symbol-too-complex"`.
