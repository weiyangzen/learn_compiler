# Research: sources/flex/src/libyywrap.c

## Purpose
This file provides the default `yywrap()` implementation for `libfl`. It tells generated scanners that no additional input sources remain when EOF is reached.

## Important APIs/data structures
- Exports `int yywrap(void)`.

## Control flow
- Always returns `1`, which by flex convention means scanning should terminate rather than continue with another input source.

## Dependencies
- Depends on flex scanner convention for `yywrap`.
- Built into `libfl`.

## Integration points
- Supplies a default implementation for scanners that do not define `yywrap` themselves and do not use `%option noyywrap`.

## Risks
- Applications wanting multi-file continuation must override this behavior.

## Test/build signals
- Its tiny size and bundling with `libmain.c` underscore that `libfl` intentionally provides minimalist defaults for common generated-scanner hooks.
