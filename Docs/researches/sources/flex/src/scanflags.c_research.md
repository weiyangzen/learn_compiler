# Research: sources/flex/src/scanflags.c

## Purpose
This file manages a small stack of scanner parsing flags used while lexing flex regular expressions and `%option` content. It provides push/pop/initialize primitives over a shared `scanflags_t` stack.

## Important APIs/Data Structures
- Global stack state:
  - `scanflags_t *_sf_stk`
  - `_sf_top_ix`
  - `_sf_max`
- Stack operations:
  - `sf_init`
  - `sf_push`
  - `sf_pop`

## Control Flow
1. `sf_init()` allocates the initial stack and seeds the top frame with zeroed flags.
2. `sf_push()` grows the backing array in fixed increments when needed and clones the current top frame into the next slot.
3. `sf_pop()` asserts that the caller is not removing the base frame, then decrements the top index.
4. Other scanflag accessors/macros defined elsewhere operate on the top frame this file maintains.

## Dependencies
- Includes `flexdef.h`.
- Depends on `scanflags_t` and diagnostics like `lerr_fatal()` being declared elsewhere.
- Intended for use by the scanner logic in `scan.l`.

## Integration Points
- Supports nested lexical modes in `scan.l`, especially contexts such as extended regex groups or whitespace/comment skipping.
- Acts as shared mutable state for scanflag convenience macros likely defined in project headers.

## Risks
- `sf_push()` uses raw `realloc()` without a temporary pointer; allocation failure would lose the original pointer before later code can react.
- The implementation assumes callers always invoke `sf_init()` before any push/pop operations.
- Because the top frame is copied wholesale, any future pointer-valued flags inside `scanflags_t` would need ownership review.

## Test/Build Signals
- Regex lexing tests involving nested mode changes and option-sensitive whitespace handling are the best signals for this file.
- The file is small, so regressions likely manifest indirectly as incorrect tokenization in `scan.l` rather than as isolated unit-test failures.
