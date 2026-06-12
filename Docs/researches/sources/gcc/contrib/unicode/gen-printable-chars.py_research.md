# Research: sources/gcc/contrib/unicode/gen-printable-chars.py

## Purpose
This generator builds `libcpp/printable-chars.inc`, a compressed table that marks Unicode code points as printable or non-printable for GCC's internal character handling.

## Important APIs/data structures
The main logic is `is_printable_char(code_point)`, which classifies a character as printable when its Unicode general category does not start with `C`. Like the combining generator, it uses a `Range` class plus `make_ranges` to compress contiguous runs and emits `printable_range_ends[]` and `is_printable[]`.

## Control flow
The script performs a full Unicode scan at import time, calling `unicodedata.category(chr(code_point))` for each value, coalescing consecutive equal booleans into ranges, and printing the resulting arrays to stdout. Debug hooks guarded by `if 0` show that the intended workflow is straightforward generation rather than interactive use.

## Dependencies
It depends on Python's `unicodedata` and optionally `pprint`. Like the combining generator, its semantics come from the Python runtime's Unicode database, not the vendored Unicode data files in this directory.

## Integration points
The include fragment is intended for `libcpp`. Its definition of printable characters is intentionally simple and broad, mapping most non-control categories to printable status for compiler-facing logic.

## Risks
The loop again uses `range(0x10FFFF)` and therefore omits `U+10FFFF`, mirroring the same edge-case bug as `gen-combining-chars.py`. The classification rule is also broader than some locale-specific notions of printability because it only excludes Unicode category `C*`, so consumers must not assume POSIX `isprint` equivalence.

## Test/build signals
The printed banner includes `unicodedata.unidata_version`, which is the main provenance signal. Stable, deterministic array output makes diffs an effective regeneration check when Python or Unicode versions change.
