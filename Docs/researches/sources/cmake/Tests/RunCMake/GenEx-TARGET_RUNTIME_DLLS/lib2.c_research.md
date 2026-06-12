# Research: sources/cmake/Tests/RunCMake/GenEx-TARGET_RUNTIME_DLLS/lib2.c

## Purpose
- Provides a minimal C translation unit for the surrounding RunCMake fixture, usually to make target creation, linking, or object/source-property evaluation possible without introducing unrelated behavior.

## Important APIs/Data Structures
- Declared/defined callable symbols include `__declspec()`.

## Control Flow
- Control flow is intentionally shallow; these fixture sources exist mainly so CMake can compile, link, or inspect targets while the higher-level test exercises generator-expression semantics.

## Dependencies
- Depends on the local toolchain selected by the fixture and on any generated headers or sibling sources included above.

## Integration Points
- Integrates with compiler/export-annotation behavior, allowing the test suite to compare generated symbol-visibility or deprecation macros against reference expectations.

## Risks
- Because the source is minimal, most regressions come from build-environment changes, target property propagation, or generated-header mismatches rather than complex runtime logic.

## Test/Build Signals
- Build/test signal is whether the file compiles/links in the target arrangement expected by the surrounding RunCMake case and whether downstream checks observe the right metadata.
