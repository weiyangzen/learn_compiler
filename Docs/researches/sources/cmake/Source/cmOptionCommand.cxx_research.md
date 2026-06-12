# Research: sources/cmake/Source/cmOptionCommand.cxx

## Purpose

`cmOptionCommand.cxx` implements the CMake-language `option()` command. It validates arguments, applies policy-controlled semantics for pre-existing normal variables, updates existing cache entries when appropriate, creates new boolean cache entries otherwise, and preserves compatibility behavior around variable clearing and warnings.

## Important APIs and Data Structures

The file exposes one function: `bool cmOptionCommand(std::vector<std::string> const& args, cmExecutionStatus& status)`. Through `status` it gains access to the current `cmMakefile`, `cmState`, and `cmStateSnapshot`.

Important external APIs used here are:

- `status.SetError(...)` for argument validation failures
- `GetPolicyStatus(cmPolicies::CMP0077)` and `GetPolicyStatus(cmPolicies::CMP0126)`
- `GetStateSnapshot().GetDefinition(...)` and `RemoveDefinition(...)`
- `cmState::GetCacheEntryValue`, `GetCacheEntryType`, `SetCacheEntryProperty`
- `AddCacheDefinition(..., cmStateEnums::BOOL)`
- `IssuePolicyWarning(...)`

## Control Flow

The command follows a compact but policy-sensitive sequence:

1. validate argument count: `option(name help)` or `option(name help initial)`
2. inspect CMP0077 and any pre-existing normal variable of the same name
3. under CMP0077 `NEW`, return early if a normal variable already exists, meaning `option()` does not overwrite it
4. under `WARN`, remember whether a warning may be needed later
5. inspect the cache entry
6. if a typed cache entry already exists, only update its `HELPSTRING` and return
7. otherwise compute the initial value from the existing untyped cache entry, default `"Off"`, or explicit third argument
8. add the cache definition as `ON` or `OFF`
9. if CMP0077 is not `NEW` but CMP0126 is `NEW`, remove the normal variable definition after caching
10. if the earlier CMP0077 `WARN` path detected a pre-existing normal variable that disappeared, emit the compatibility warning

The function returns `true` for all non-fatal command outcomes, including "ignored because a normal variable already exists."

## Dependencies

The implementation depends on the execution/makefile/state stack rather than generators. `cmPolicies`, `cmState`, `cmStateSnapshot`, `cmValue`, and `cmStringAlgorithms` provide all of the required semantics.

## Integration Points

This function is part of the CMake-language command layer. It mediates between listfile execution and the persistent cache, and its policy checks are integration points with the broader policy system. It also affects downstream configure behavior by deciding whether a variable is stored in the cache, left as a local normal variable, or both.

## Risks

Most risk comes from policy interactions. CMP0077 and CMP0126 together decide whether `option()` respects a pre-set normal variable, clears it, or warns about compatibility behavior. A change here can silently alter configure-time semantics for existing projects. Another subtlety is the handling of pre-existing uninitialized cache entries: the code intentionally reuses that value as the initial option state before typing the cache entry as `BOOL`.

## Test/Build Signals

Important signals are configure-time rather than build-time: argument-count errors, CMP0077 behavior under `OLD/WARN/NEW`, CMP0126 interaction, retention of cache help strings, and correct boolean normalization to `ON`/`OFF`. Policy regression tests are the most relevant coverage for this file because the implementation is short but semantics-heavy.
