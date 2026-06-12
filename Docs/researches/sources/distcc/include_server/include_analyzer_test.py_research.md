# Research: sources/distcc/include_server/include_analyzer_test.py

## Purpose
This is the main end-to-end regression suite for include analysis. It verifies recursive include discovery, computed includes, command-line macro effects, cache reuse, absolute include handling, stat-reset-trigger invalidation, `#include_next`, symlink-aware `..` resolution, and directory-vs-file probing behavior.

## Important APIs/Data Structures
- `IncludeAnalyzerTest`
- `ProcessCompilationCommandLine(cmd, cwd)`: test helper that parses a command and calls `ProcessCompilationCommand()`.
- `CanonicalPathsForTestData(...)` and `RetrieveCanonicalPaths(...)`: normalize closure outputs for comparison.

## Control Flow
`setUp()` creates a `IncludeAnalyzerMemoizingNode` when the `algorithm` loop selects `basics.MEMOIZING`. Individual tests then:
1. Run specific compile commands against fixtures under `test_data`.
2. Compare the analyzer’s canonical closure against expected fixture paths.
3. In some cases monkeypatch internal methods or filesystem/stat functions to assert reuse or forced invalidation.

Highlights:
- `test_AdvancedComputedIncludes` checks computed-include expansion, cache reuse on repeated requests, recomputation after `-D` changes, and function-like macros passed on the command line.
- `test_AbsoluteIncludes` verifies `opt_unsafe_absolute_includes` causes the analyzer to ignore absolute include exploration rather than recursing into it.
- `test_StatResetTriggers` simulates watched-path changes and verifies generation bumps plus closure changes.
- `test_DotdotInInclude` checks symlink-sensitive `..` resolution without infinite recursion.
- `helper_test_IncludeAnalyzer` and its callers cover ordinary includes, computed includes, `#include_next`, and rejecting directory matches when a regular file is required.

## Dependencies
- Local modules: `basics`, `cache_basics`, `parse_command`, `statistics`, `include_analyzer_memoizing_node`
- Stdlib: `os`, `re`, `glob`, `shutil`, `tempfile`, `unittest`

## Integration Points
- This suite is the clearest executable specification for how `parse_command`, `parse_file`, `macro_eval`, `cache_basics`, and the memoizing analyzer should cooperate.
- The final loop runs the same suite over configured analyzer implementations, though only `basics.MEMOIZING` is active here.

## Risks
- Extensive monkeypatching of `glob.glob`, `os.stat`, and `cache_basics._OsPathIsFile` means failures can be hard to localize when state restoration breaks.
- Many expectations rely on fixture paths and symbolic links under `test_data`; portability depends on those fixtures behaving like a Unix filesystem.
- The suite does not exercise the socket protocol or compression path directly; those are left to other modules.

## Test/Build Signals
- This is the primary regression signal for correctness of non-system include closure approximation.
- It specifically signals whether memoization, computed-include expansion, and filesystem invalidation remain sound enough for incremental builds.
