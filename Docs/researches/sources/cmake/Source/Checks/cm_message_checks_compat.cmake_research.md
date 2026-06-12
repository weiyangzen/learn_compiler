# Research: sources/cmake/Source/Checks/cm_message_checks_compat.cmake

## Purpose
Provides a tiny compatibility shim so newer `message(CHECK_START/CHECK_PASS/CHECK_FAIL ...)` behavior can be used when available but older CMake versions still get sensible status output.

## Important APIs/Data Structures
- The single API is `macro(cm_message_checks_compat description startVar passVar failVar)`.
- It computes the message mode tokens to assign into caller-provided variables based on the running `CMAKE_VERSION`.

## Control Flow
- Callers invoke the macro before a configure-time probe, then pass the filled variables to `message(...)` calls.
- Newer CMake versions get structured check output; older versions fall back to plain `STATUS` messages with a similar text shape.

## Dependencies
- Depends only on `CMAKE_VERSION` and basic CMake macro semantics.

## Integration Points
- Included by multiple probe scripts in `Source/Checks` to keep their logging style uniform across supported CMake bootstrap versions.

## Risks
- This is tiny but central: if its version threshold or output tokens are wrong, many probe scripts will emit confusing or duplicated status lines.

## Test/Build Signals
- Signal is visible in configure output formatting rather than in generated binaries.
