# Research: sources/gcc/gcc/rust/util/make-rust-unicode.py

## Purpose
This script generates a C++ header containing Unicode normalization and character-property tables for the GCC Rust frontend. It reads selected upstream Unicode data files and emits Rust-specific lookup tables for decomposition, recomposition, canonical combining class values, alphabetic ranges, numeric codepoints, and NFC quick-check ranges.

## Important APIs/Data Structures
- Global tables populated during parsing:
  - `decomposition_map: dict[int, list[int]]`
  - `ccc_table: dict[int, int]`
  - `composition_exclusion_ranges: list[Range]`
  - `alphabetic_ranges: list[Range]`
  - `nfc_qc_no_ranges: list[Range]`
  - `nfc_qc_maybe_ranges: list[Range]`
  - `numeric_codepoints: list[int]`
- Parsing helpers:
  - `binary_search_ranges(ranges, target)`: membership test over half-open stored ranges.
  - `parse_codepoint_range(range_str)`: parses either `XXXX` or `XXXX..YYYY` into a half-open `(start, end)` tuple.
  - `read_unicode_data_txt(filepath)`: extracts numeric categories, canonical combining classes, and canonical decomposition mappings from `UnicodeData.txt`.
  - `read_derived_norm_props_txt(filepath)`: extracts composition exclusions and NFC quick-check ranges.
  - `read_derived_core_props_txt(filepath)`: extracts `Alphabetic` ranges.
- Emitters:
  - `write_decomposition()`
  - `write_recomposition()`
  - `write_ccc()`
  - `write_alphabetic()`
  - `write_numeric()`
  - `write_nfc_qc()`
- `main()`: validates argument count, loads the three data files, prints the generated C++ header prelude, then emits all tables inside `namespace Rust`.

## Control Flow
1. `main()` expects exactly three file arguments: `UnicodeData.txt`, `DerivedNormalizationProps.txt`, and `DerivedCoreProperties.txt`.
2. Each reader scans its file line-by-line, strips comments where needed, parses codepoints/ranges, and appends to the relevant global table.
3. After parsing, `main()` prints:
  - the GCC copyright banner,
  - `#include "rust-system.h"`,
  - constants for alphabetic-range and numeric-codepoint counts,
  - all generated map/array initializers.
4. `write_recomposition()` derives its output from `decomposition_map` filtered by `composition_exclusion_ranges`.

The generated output is meant to be redirected into `rust-unicode-data.h`.

## Dependencies
- Python standard library:
  - `sys`
  - `typing.Tuple`
- External input files from the Unicode Character Database.
- No project-local Python modules.

## Integration Points
- This is a code-generation step feeding a C++ header consumed by the Rust frontend.
- The emitted tables are in C++ `std::map` and `std::array` syntax, matching the surrounding GCC Rust runtime expectations.
- Numeric/alphabetic/NFC property tables likely support lexer, identifier validation, or Unicode normalization behavior elsewhere in the frontend.

## Risks
- The script relies on mutable module-level globals, so reuse within a long-running Python process would require manual cleanup.
- `write_numeric()` references loop variable `i` after the loop; if `numeric_codepoints` were ever empty, that path would fail.
- Range semantics are half-open internally but checked with `start <= target <= end - 1`; correct but easy to misread or accidentally break.
- Decomposition parsing asserts that mappings contain at most two codepoints, which is valid for the intended NFC-related subset but makes assumptions about the input contract.
- Input validation is minimal beyond assertions and argument count; malformed upstream files will fail abruptly.

## Test/Build Signals
- The header comment documents the expected invocation and redirection pattern.
- Successful output depends on current Unicode data files matching the parser’s assumptions about column counts and property spellings.
- The generated C++ contains count constants and initializer lists, so integration tests should verify both Python generation and downstream C++ compilation.
- Useful validation targets include:
  - known decomposition/recomposition pairs,
  - CCC entries,
  - presence of alphabetic and numeric tables,
  - NFC quick-check range counts.
