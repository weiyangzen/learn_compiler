# Research: sources/distcc/include_server/include_analyzer_memoizing_node_test.py

## Purpose
This unittest module validates the memoizing-node include analyzer’s graph semantics and one realistic integration path against distcc-like command lines.

## Important APIs/Data Structures
- `IncludeAnalyzerMemoizingNodeUnitTest`
- `_ToString(include_closure)`: converts indexed closures into readable strings.
- `_ConstructDistccCommandLine(src_stem)`: synthesizes a representative compile command.
- Test targets:
  - `_CalculateIncludeClosureExceptSystem`
  - `ProcessCompilationCommand`

## Control Flow
`setUp()` creates a fresh `IncludeAnalyzerMemoizingNode` and exposes its key maps. The tests then:
1. Build a handcrafted cyclic graph `A -> B -> C -> B` plus a dummy node path and verify closure flattening behavior, including aggregation of multiple absolute aliases for one realpath.
2. Switch into `test_data/distcc`, parse a distcc-style command line, run `ProcessCompilationCommand()`, and verify the resulting include closure contains the expected source and header set with no absolute alias records.

## Dependencies
- Local modules: `basics`, `parse_command`, `cache_basics`, `include_analyzer_memoizing_node`
- Stdlib: `os`, `time`, `unittest`

## Integration Points
- Exercises `parse_command.ParseCommandArgs()` together with the memoizing analyzer.
- Uses the analyzer’s realpath, directory, and includepath maps to decode closure results.
- The distcc-flavored test acts as a narrow contract between command parsing and graph-based include analysis.

## Risks
- The handcrafted graph test uses 3-tuple nodes, while production code stores a 4th support-record slot; the closure walker only needs the first three positions, so the test is intentionally partial.
- The distcc integration test depends on a specific `test_data/distcc` fixture layout and on successful compiler-default setup.
- No assertions target support invalidation logic directly; that behavior is mostly covered by higher-level integration tests.

## Test/Build Signals
- Strong direct signal for `_CalculateIncludeClosureExceptSystem()` behavior with cycles, dummy nodes, and multiple absolute aliases.
- Strong integration signal that a realistic compile command produces a stable include closure over the distcc fixture tree.
