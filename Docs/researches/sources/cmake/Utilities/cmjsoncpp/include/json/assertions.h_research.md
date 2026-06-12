# Research: sources/cmake/Utilities/cmjsoncpp/include/json/assertions.h

## Purpose
`assertions.h` defines JsonCpp's assertion and failure macros, routing internal invariant and precondition failures either to exceptions or to `assert`/`abort` depending on build configuration.

## Important APIs/Data Structures
- `JSON_ASSERT(condition)` checks internal assumptions.
- `JSON_FAIL_MESSAGE(message)` reports an unrecoverable logic/precondition error with a formatted message.
- `JSON_ASSERT_MESSAGE(condition, message)` combines a conditional check with the formatted failure path.
- The exception-enabled branch throws `Json::throwLogicError(...)`; the non-exception branch relies on `assert` and `abort`.
- `OStringStream` from `config.h` is used to build failure messages.

## Control Flow
- Macro expansion is controlled by `JSON_USE_EXCEPTION`.
- In exception mode:
  - failed asserts throw `LogicError`,
  - explicit fail macros build a string, throw, then call `abort()` as an unreachable fallback.
- In non-exception mode:
  - `JSON_ASSERT` maps to `assert(condition)`,
  - `JSON_FAIL_MESSAGE` records the text in an assertion expression and aborts in release builds.

## Dependencies
- Includes `config.h` unless building the amalgamated header.
- Uses `<cstdlib>` and `<sstream>`.
- Depends on `Json::throwLogicError` and `OStringStream`, declared through other JsonCpp headers.

## Integration Points
- These macros are used throughout JsonCpp implementation code to guard internal logic rather than user-facing parse errors.
- The selected behavior must match the rest of the library's exception policy, especially the exception classes declared in `value.h`.

## Risks
- Macros can evaluate message expressions even in fatal paths, so side effects inside arguments would be undesirable.
- Behavior changes significantly with `JSON_USE_EXCEPTION`; downstream code that assumes exceptions or assumes hard aborts must align with the build.
- In release/no-exception builds, failures terminate the process, which is acceptable for invariant bugs but severe if misused for input validation.

## Test/Build Signals
- The file comment explicitly says these macros should not be reachable from malicious input, only from precondition violations or internal logic errors.
- Coverage of this file usually comes indirectly through negative tests or debug assertions in implementation code rather than dedicated unit tests.
