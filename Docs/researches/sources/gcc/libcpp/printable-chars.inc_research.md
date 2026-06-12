# Research: sources/gcc/libcpp/printable-chars.inc

## Purpose
`printable-chars.inc` is a generated Unicode classification table. It encodes alternating printable/non-printable code point ranges as compact arrays consumed elsewhere in libcpp to answer “is this code point printable?” without shipping the Python generator into the runtime path.

## Important APIs/data structures
- `static const cppchar_t printable_range_ends[]`: sorted end points of consecutive ranges. Each entry terminates one run of identical printable status.
- `static const bool is_printable[]`: parallel bitmap of the status associated with each range in `printable_range_ends`.
- File header comment: records the generator path `contrib/unicode/gen-printable-chars.py` and the Unicode version used, `12.1.0`.

## Control flow
This include file has no executable control flow of its own. Its runtime behavior is defined by the consumer that binary-searches or linearly scans `printable_range_ends` and then indexes the corresponding boolean in `is_printable`. The data alternates between non-printable and printable spans, beginning with code points up to `0x1f` as non-printable and continuing through the Unicode space represented by the chosen generator version.

## Dependencies
- Depends only on the consuming translation unit defining `cppchar_t` and including this file in an appropriate scope.
- Build-time dependency is the generator script mentioned in the header comment plus the Unicode data it used.

## Integration points
- Intended to be `#include`d by a libcpp source file that needs printable-character classification.
- The generated table version is part of libcpp’s Unicode policy surface; upgrading Unicode support requires regenerating this file and ensuring callers still agree on semantics.

## Risks
- It is version-pinned to Unicode 12.1.0 in the generated comment, so newer Unicode printable classifications are not reflected until regeneration.
- Because this is raw generated data, accidental manual edits are hard to review meaningfully and easy to desynchronize from the generator.
- Consumers must assume the two arrays remain length-matched and sorted; corruption would silently misclassify code points.

## Test/build signals
- Build signal is simply that the include compiles in contexts where `cppchar_t` and `bool` are available.
- Runtime signal depends on consumer tests for printable/non-printable classification at representative range boundaries.
- The provenance comment is the main maintenance signal for when regeneration is required.
