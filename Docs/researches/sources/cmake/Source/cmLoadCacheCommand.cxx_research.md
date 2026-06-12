# Research: sources/cmake/Source/cmLoadCacheCommand.cxx

## Purpose

This source file implements the `load_cache()` command. It supports two distinct behaviors: importing entries from one or more external `CMakeCache.txt` files into the current CMake instance, and a `READ_WITH_PREFIX` mode that reads selected cache entries into local variables with a user-supplied prefix.

## Important APIs and Data Structures

- `cmLoadCacheCommand(std::vector<std::string> const&, cmExecutionStatus&)` is the exported command implementation.
- Private helpers:
  - `ReadWithPrefix(...)` implements the `READ_WITH_PREFIX` command form.
  - `CheckLine(...)` parses one textual cache line and conditionally writes a prefixed local variable.
- `std::set<std::string>` is used twice in normal mode:
  - `excludes` stores cache-entry names that should not be imported.
  - `includes` stores internal-cache names that should be imported.
- `cmState::Role` gates script-mode usage.

## Control Flow

1. `cmLoadCacheCommand` rejects empty argument vectors immediately.
2. If the second argument is `READ_WITH_PREFIX`, control is delegated to `ReadWithPrefix`.
3. Otherwise, the command checks the current `cmState::Role`. In non-project roles, only the prefixed read form is allowed, so normal cache import fails in script mode.
4. For normal imports, the function scans the argument list twice:
  - first to collect `EXCLUDE` entries until `INCLUDE_INTERNALS`
  - then to collect `INCLUDE_INTERNALS` entries until `EXCLUDE`
5. It then iterates the leading build-directory arguments until one of the option markers is reached and calls `mf.GetCMakeInstance()->LoadCache(...)` for each directory, passing the exclusion and inclusion sets.
6. `ReadWithPrefix` validates that a prefix was provided, constructs `<dir>/CMakeCache.txt`, checks file existence, and prepares a set of requested variable names from the remaining arguments.
7. It reads the cache file in fixed-size blocks through `cmsys::ifstream`, manually assembles complete lines to avoid platform-specific stream issues, and calls `CheckLine` for each completed line.
8. `CheckLine` uses `cmake::ParseCacheEntry` to extract `var`, `value`, and `type`. If the variable was requested, it prefixes the name and either defines or removes the local makefile variable based on whether the cache value is empty.

## Dependencies

- Uses `cmExecutionStatus` and `cmMakefile` for command execution and variable mutation.
- Uses `cmake`, `cmState`, and `cmStateTypes` for cache parsing and current-role inspection.
- Uses `cmSystemTools` for cache-file existence checks.
- Uses `cmsys::ifstream` from `cmsys/FStream.hxx` for file input.

## Integration Points

- `cmLoadCacheCommand.h` exposes this command to registration code.
- Normal mode delegates the actual cache import to `cmake::LoadCache`, making this file mostly an argument parser and policy gate for that broader subsystem.
- `READ_WITH_PREFIX` integrates imported values only into the local `cmMakefile` scope, not the global cache, so it acts as a read-only extraction bridge from another build tree.

## Risks

- The command grammar is positional and somewhat implicit. The code assumes directories appear before `EXCLUDE` or `INCLUDE_INTERNALS`, and option ordering affects which names land in each set.
- `READ_WITH_PREFIX` keying on `args[1]` means the command expects a specific caller argument layout; registration code must pass the canonical vector shape.
- The block-based manual line reader is intentionally low-level. It exists for portability, but newline and carriage-return handling are easy to regress.
- Empty cache values remove the prefixed definition rather than setting it to an empty string, which may surprise callers expecting a present-but-empty variable.

## Test and Build Signals

- The explicit script-mode error path, `Only load_cache(READ_WITH_PREFIX) may be used in script mode`, is a strong behavioral contract for tests.
- `READ_WITH_PREFIX` has clear failure signals for missing prefix and missing `CMakeCache.txt`, indicating direct negative tests.
- Successful normal-mode operation relies on `cmake::LoadCache` being callable with include/exclude sets, so compilation verifies that API contract remains intact.
