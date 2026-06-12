# Research: sources/gcc/fixincludes/tests/base/ansi/stdlib.h

## Purpose
This fixture is the expected output of the NeXT `next_volitile` fix. It verifies that `volatile` is removed from `abort`/`exit`-style function prototypes in old NeXT headers.

## Important APIs/Data Structures
- Guard macro under test: `NEXT_VOLITILE_CHECK`.
- Example fixed declaration: `extern void abort();`

## Control Flow
1. Under the test guard, the corrected declaration is emitted.
2. The transformation preserves the function declaration while removing the invalid `volatile` function-return qualifier.

## Dependencies
- Derived from `inclhack.def` rule `next_volitile`.
- Targets legacy NeXT header syntax.

## Integration Points
- Part of the NeXT-focused regression fixtures beside `ansi/math.h` and `bsd/libc.h`.
- Demonstrates a straightforward format rewrite emitted through the `fixincludes` pipeline.

## Risks
- The original rule name preserves the historical misspelling `volitile`, so tooling and documentation must match that exact identifier.
- The fixture validates the textual rewrite, not whether all affected declarations in the original header were covered.

## Test/Build Signals
- `NEXT_VOLITILE_CHECK` is the explicit regression trigger.
- The key signal is a plain `extern void abort();` line with no `volatile`.
- The generated preamble confirms the file is expected fixed output.
