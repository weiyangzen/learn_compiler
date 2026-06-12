# Research: sources/gcc/fixincludes/tests/base/bsd/libc.h

## Purpose
This fixture records the expected output of the NeXT `next_template` fix. It verifies that a function parameter named `template`, which conflicts with a C++ keyword, is rewritten to a neutral form.

## Important APIs/Data Structures
- Guard macro under test: `NEXT_TEMPLATE_CHECK`.
- Example transformed declaration: `extern mumble( char *);`

## Control Flow
1. When the check macro is defined, the fixed declaration is exposed.
2. The parameter name is removed from the old declaration pattern, leaving only the type.

## Dependencies
- Derived from `inclhack.def` rule `next_template`.
- Targets legacy NeXT `bsd/libc.h` behavior.

## Integration Points
- Part of the NeXT compatibility regression group with `ansi/math.h` and `ansi/stdlib.h`.
- Demonstrates a simple format-based reserved-word repair.

## Risks
- Removing the parameter name is safe for prototypes but loses some source readability.
- The fixture validates a very specific old syntax pattern rather than broad header semantics.

## Test/Build Signals
- `NEXT_TEMPLATE_CHECK` is the explicit signal.
- The absence of the identifier `template` in the fixed declaration is the expected output.
- The generated preamble marks this as `fixincludes` output.
