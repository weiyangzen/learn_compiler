# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-26.c

## Purpose
Checks that C11 plus `-pedantic` emits warnings, not errors, for `_BitInt` and `wb` extensions outside C23.

## Important APIs/Data Structures
Same declaration matrix as `bitint-23.c`, but built with `-std=c11 -pedantic` so every non-`__extension__` use carries a `dg-warning`.

## Control Flow
Declarations and preprocessor expressions only.

## Dependencies
Requires `bitint` and `-std=c11 -pedantic`.

## Integration Points
Exercises pedantic diagnostic classification for extension syntax in a pre-C23 language mode.

## Risks
A regression here would either under-warn or over-reject extension code, both of which change GCC's user-visible compatibility story.

## Test/Build Signals
Compile-only signal through the expected warnings.
