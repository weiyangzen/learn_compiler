# Research: sources/cmake/Tests/CMakeLib/testUTF8.cxx

## Purpose
This file validates UTF-8 decoding and whole-string validation helpers. It supplies a curated set of valid codepoints, malformed byte sequences, valid strings, and invalid strings.

## Important APIs/Data Structures
- `cm_utf8_decode_character(begin, end, &uc)` and `cm_utf8_is_valid`.
- `test_utf8_entry` pairing a byte sequence with its decoded Unicode scalar value.
- Static arrays `good_entry`, `bad_chars`, `good_strings`, and `bad_strings`.
- Reporting helpers `byte_array_print`, `report_good`, `report_bad`, `report_valid`, and `report_invalid`.

## Control Flow
- `testUTF8` iterates through valid single-character entries, checking both decoding and string validity.
- It iterates through malformed character sequences, expecting decode failure and invalidity.
- It separately validates complete good and bad strings.
- Any failed case sets `result = 1`; the final result is returned.

## Dependencies
- `<cm_utf8.h>` is the subject under test.
- `cm::string_view`.
- C stdio for formatted byte-level reporting.

## Integration Points
- Tests the low-level UTF-8 helpers that other text-processing code can rely on for byte validation and decoding.
- Includes RFC-3629-style edge cases such as overlong encodings, surrogate halves, and the maximum valid codepoint.

## Risks
- Coverage is table-driven and finite, so uncommon malformed sequences outside the curated set may still go untested.
- Diagnostics assume string data can be printed safely as C strings, which is acceptable here because the test inputs are static literals.

## Test/Build Signals
- Prints `pass` or `FAIL` messages with byte arrays and decoded values for every case.
- Returns `1` if any decode or validity expectation is violated; otherwise returns `0`.
