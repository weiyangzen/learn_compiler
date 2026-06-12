# Research: sources/flex/tests/extended.txt

## Purpose
This compact fixture appears tailored for extended regular-expression tests by separating a full lowercase alphabet line from a short uppercase line. It gives scanners predictable runs for case-sensitive and range-based matching.

## Important APIs / Data Structures
There are no APIs. The core data structure is two lines with distinct character ranges: one lowercase a-z sequence and one uppercase `ABCD`.

## Control Flow
A scanner consumes the lowercase sequence first, hits a newline, then consumes the uppercase sequence. That split is useful for tests that compare multiple regex alternatives or start conditions across line boundaries.

## Dependencies
Meaning depends on the external extended-regex scanner under test.

## Integration Points
It integrates with tests that need clear contiguous alphabetic spans, likely to exercise extended-option parsing or shorthand regex behavior.

## Risks
The fixture is minimal and does not include punctuation, digits, or malformed cases. It provides signal only for a narrow slice of regex behavior.

## Test / Build Signals
Expected success is correct differentiation of the two lines by the associated scanner. Build relevance is as deterministic regex input.
