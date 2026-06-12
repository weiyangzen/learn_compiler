# Research: sources/cmake/Source/CTest/cmCTestTypes.cxx

## Purpose
Implements a tiny type-conversion helper for CTest runtime policy values, specifically conversion from user-facing strings into output truncation policy enums.

## Important APIs/Data Structures
- `cmCTestTypes::SetTruncationMode` maps `tail`, `middle`, and `head` strings onto `TruncationMode` enum values and rejects unknown strings.

## Control Flow
- The function is a straight string-to-enum decoder used during option/custom-file ingestion.
- Failure is reported as `false`, leaving the caller responsible for logging and fallback behavior.

## Dependencies
- Depends on the paired header and `cm::string_view` support.

## Integration Points
- Used by `cmCTestTestHandler` when it reads `CTEST_CUSTOM_TEST_OUTPUT_TRUNCATION` and similar user-facing settings.

## Risks
- The accepted vocabulary is intentionally tiny; any spelling drift in user configuration becomes a runtime error path in callers.
- There is no fallback coercion beyond exact string matching.

## Test/Build Signals
- Signal is indirect: callers log invalid truncation values and continue or fail according to their own policy.
