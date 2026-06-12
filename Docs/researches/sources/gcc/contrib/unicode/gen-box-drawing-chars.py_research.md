# Research: sources/gcc/contrib/unicode/gen-box-drawing-chars.py

## Purpose
This generator produces `gcc/text-art/box-drawing-chars.inc`, a compact lookup table of Unicode box-drawing characters used by GCC text-art output.

## Important APIs/data structures
The only real API is `get_box_drawing_char_name(up, down, left, right)`, which maps directional booleans to a Unicode character name consumable by `unicodedata.lookup`. The implicit data structure is the 4-bit direction mask iterated by the top-level loop over `range(16)`.

## Control flow
The script iterates all 16 direction combinations, normalizes opposing directions into `vertical` and `horizontal`, builds a Unicode box-drawing character name, resolves it with `unicodedata.lookup`, and prints a C initializer line containing the code point and a human-readable comment. Output goes to stdout and is meant to be redirected into the include fragment.

## Dependencies
The only runtime dependency is Python's `unicodedata` module and the Unicode version embedded in the Python interpreter. There is no dependency on GCC internals beyond the expected output format.

## Integration points
The generated include is consumed by GCC's text-art support. Because the script emits a full comment for every entry, it also acts as executable documentation for the mapping between direction bit patterns and chosen Unicode glyphs.

## Risks
The implementation currently always emits `LIGHT` variants and does not model mixed light/heavy box-drawing combinations, so its domain is intentionally narrower than the full Unicode box-drawing block. The name-building logic depends on Python's Unicode character names matching exactly; if a future Unicode database or local expectation diverges, lookup failures will abort generation.

## Test/build signals
The strongest build signal is that `unicodedata.lookup(name)` succeeds for all 16 combinations and the script prints a 16-entry C table. Because output is fully deterministic, diffs in the generated `.inc` file are a reliable signal that Python's Unicode database changed.
