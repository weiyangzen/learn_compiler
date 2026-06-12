# Research: sources/gcc/fixincludes/tests/base/assert.h

## Purpose
This fixture combines several expected `assert.h` repairs from `inclhack.def`, covering AIX, Alpha, and broken-header dependency fixes. It verifies that `fixincludes` can both wrap includes and rewrite declarations/macros in one transformed header.

## Important APIs/Data Structures
- Guard wrappers introduced by wrap fixes:
  `FIXINC_WRAP_ASSERT_H_BROKEN_ASSERT_STDLIB`
  `FIXINC_WRAP_ASSERT_H_BROKEN_ASSERT_STDIO`
- Check macros represented:
  `AIX_ASSERT_CHECK`
  `ALPHA___ASSERT_CHECK`
  `ALPHA_ASSERT_CHECK`
  `BROKEN_ASSERT_STDIO_CHECK`
  `BROKEN_ASSERT_STDLIB_CHECK`
- Important transformed APIs:
  `static_assert` guarded away from C++
  `__assert(const char *, const char *, int)`
  `assert(EX)` macro without the superfluous `(int)` cast

## Control Flow
1. The file starts with wrapper guards emitted by `wrap` fixes that inject `<stdlib.h>` and `<stdio.h>` as needed.
2. Each named check macro gates its own repaired declaration or macro.
3. The nested wrapper structure ensures include insertion is idempotent.

## Dependencies
- Originates from multiple `inclhack.def` rules:
  `aix_assert`
  `alpha___assert`
  `alpha_assert`
  `broken_assert_stdio`
  `broken_assert_stdlib`
- Depends on `<stdlib.h>`, `<stdio.h>`, and `__cplusplus`.

## Integration Points
- Acts as a concentrated regression artifact for multiple independent fixes targeting the same header.
- Demonstrates how `fixincludes` composes `wrap` and `format` transformations into one generated output.

## Risks
- Multi-fix composition is the key risk: rule ordering matters, and a change in one assert-related fix can affect surrounding wrapper structure.
- The nested wrapper macros are generated names; accidental drift in naming conventions would alter expected output broadly.

## Test/Build Signals
- Presence of the wrapper macros and all five check sections is the main signal.
- This file is a strong integration test because it covers multiple fix styles in one header.
- Generated preamble confirms that the result came through the normal output path.
