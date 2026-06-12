# Research: sources/cmake/Source/cmMarkAsAdvancedCommand.cxx

## Purpose
Implements the `mark_as_advanced` CMake command, which manipulates the `ADVANCED` cache-entry property and preserves compatibility around missing-cache-entry behavior.

## Important APIs/data structures
- Single command entry point: `bool cmMarkAsAdvancedCommand(std::vector<std::string> const&, cmExecutionStatus&)`.
- Uses local control flags `overwrite`, `oldBehavior`, `ignoreVariable`, and `issueMessage`.
- Interacts with cache state through `cmMakefile`, `cmState`, and `cmake::AddCacheEntry`.

## Control flow
- Validates that at least one argument is present.
- Parses optional leading mode `CLEAR` or `FORCE`, which controls whether `ADVANCED` becomes `"0"` or `"1"` and whether existing property values may be overwritten.
- For each variable, examines policy `CMP0102`:
  `WARN` may emit a policy diagnostic for missing cache entries,
  `OLD` may create a dummy uninitialized cache entry,
  `NEW` ignores names not already present in the cache.
- After policy handling, the command sets the `ADVANCED` cache property if needed.

## Dependencies
- Depends on diagnostic and policy machinery: `cmDiagnostics`, `cmPolicies`, `cmExecutionStatus`, `cmMakefile`, `cmState`, and `cmSystemTools`.

## Integration points
- Participates in the script-execution path for CMake command processing.
- Its observable effect is on cache-entry metadata, which changes how variables are presented in CMake GUIs and cache editors.

## Risks
- Behavior is policy-sensitive; changes can affect old projects that relied on creation of implicit cache entries.
- The internal `"This should never happen..."` error path indicates assumptions about cache creation order that could be violated by future refactors.

## Test/build signals
- Coverage should include `FORCE`, `CLEAR`, existing cache entries, missing cache entries under `OLD/WARN/NEW`, and preservation of explicit existing `ADVANCED` values when not overwriting.
- Diagnostic tests should validate CMP0102 warning text and ignore behavior under `NEW`.
