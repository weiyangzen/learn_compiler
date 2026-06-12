# Research: sources/gcc/contrib/unicode/gen-combining-chars.py

## Purpose
This script generates `libcpp/combining-chars.inc`, compressing the Unicode space into contiguous ranges tagged as combining or non-combining for preprocessor and diagnostic logic.

## Important APIs/data structures
The key pieces are `is_combining_char(code_point)`, the `Range` class, and `make_ranges(value_callback)`. The emitted data structures are two parallel C arrays: `combining_range_ends[]` and `is_combining[]`.

## Control flow
At module load time the script scans the Unicode scalar range, classifies each code point using `unicodedata.combining(chr(code_point)) != 0`, and coalesces adjacent identical results into `Range` objects. It then prints a generated-file banner, followed by the range-end and boolean arrays.

## Dependencies
It depends on `unicodedata` and, for optional debug printing, `pprint`. Behavior is tied to the Unicode database version shipped with the executing Python interpreter rather than a vendored upstream Unicode file.

## Integration points
The output include is meant for `libcpp`, where a compact range table is preferable to direct Python-based classification. The generated comment includes `unicodedata.unidata_version`, providing provenance for downstream regenerations.

## Risks
The scan loop uses `range(0x10FFFF)`, which stops at `0x10FFFE` and omits the final valid scalar value `U+10FFFF`; that is a real edge-case correctness risk. The full-space scan is also interpreter-version-sensitive, so two developers with different Python Unicode databases can generate different tables.

## Test/build signals
A successful run emits two arrays of matching logical length and a banner carrying the Python Unicode version. Table size changes or a changed `unidata_version` string are the main signals that a regeneration needs review.
