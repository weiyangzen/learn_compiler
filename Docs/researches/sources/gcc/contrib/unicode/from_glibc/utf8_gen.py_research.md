# Research: sources/gcc/contrib/unicode/from_glibc/utf8_gen.py

## Purpose
This script generates a glibc-style `UTF-8` charmap file from Unicode upstream data. In GCC's subset it is both a standalone generator and a reused dependency for `gen_wcwidth.py`, which shells out to it to obtain width data.

## Important APIs/data structures
Key functions are `process_range`, `process_charmap`, `convert_to_hex`, `write_header_charmap`, `write_header_width`, and `process_width`. The Hangul naming tables `JAMO_INITIAL_SHORT_NAME`, `JAMO_MEDIAL_SHORT_NAME`, and `JAMO_FINAL_SHORT_NAME` are important embedded data structures used to expand Hangul syllable ranges into explicit names.

## Control flow
`__main__` parses CLI arguments, loads Unicode attributes through `unicode_utils.fill_attributes`, filters three auxiliary property files into line lists, and writes a file literally named `UTF-8`. It emits a `CHARMAP` section by walking `UnicodeData.txt`, special-casing control names, range compression, surrogates, and Hangul syllables. It then emits a `WIDTH` section by layering width rules in precedence order: East Asian wide/fullwidth, combining marks, Hangul V/T jamo, default-ignorable code points, and explicit special cases like U+00AD and U+115F.

## Dependencies
The script depends on `argparse`, `re`, and the sibling `unicode_utils` module. Semantically it depends on four upstream Unicode inputs: `UnicodeData.txt`, `DerivedCoreProperties.txt`, `EastAsianWidth.txt`, and `HangulSyllableType.txt`.

## Integration points
Its main integration point is glibc locale/charmap generation, but within this repository `gen_wcwidth.py` reuses it as a black-box producer for `WIDTH` output. The generated `UTF-8` file is the handoff artifact; consumers parse sections by sentinel lines like `WIDTH` and `END WIDTH`.

## Risks
The script writes to a hard-coded output filename in the current directory, which makes concurrent invocations and out-of-tree automation brittle. Much of the parsing assumes exact upstream record shapes and silently filters out reserved ranges in some inputs but not others. Width policy is intentionally opinionated, so differences from Unicode defaults can look like bugs if the consumer is expecting raw standard properties.

## Test/build signals
A successful run produces a concrete `UTF-8` file with `END CHARMAP` and `END WIDTH` markers. The script embeds the passed `--unicode_version` into the width header comments, and the comments explicitly reference `make check` failures as the reason reserved code points are filtered from width inputs.
