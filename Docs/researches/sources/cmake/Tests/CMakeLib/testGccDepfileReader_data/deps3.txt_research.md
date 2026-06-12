# Research: sources/cmake/Tests/CMakeLib/testGccDepfileReader_data/deps3.txt

## Purpose
Expectation fixture for escaped and special-character dependency paths.

## Important APIs/Data Structures
- One rule `main.o`.
- Dependencies include spaces, `#`, `$`, backslashes, and trailing backslash forms.

## Control Flow
- Parsed into structured dependencies by `readPlainDepfile()` and compared against the parser output for `deps3.d`.

## Dependencies
- Used exclusively by the depfile-reader unit test.

## Integration Points
- Guards the parser’s handling of GCC depfile escaping rules, which is one of the trickiest parts of the format.

## Risks
- Escape semantics are easy to regress; this file is high-signal despite its small size.

## Test/Build Signals
- Positive expectation fixture for `deps3.d`.
