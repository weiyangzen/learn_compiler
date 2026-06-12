# Research: sources/distcc/include_server/include_analyzer_memoizing_node.py

## Purpose
This module implements the concrete include-analysis algorithm used by the include server: a memoized summary-graph traversal that tracks include closure, supports computed includes, reuses nodes across equivalent resolutions, and invalidates memoized results when macro definitions change relevant support sets.

## Important APIs/Data Structures
- Resolution-mode constants: `RESOLVED`, `QUOTE`, `ANGLE`, `NEXT`
- `UnionCache`: interns frozensets and memoizes their unions.
- `SupportRecord`: stores a node’s symbol support set and validity flag.
- `SupportMaster`: reverse index from symbol to dependent support records; `InvalidateRecords(symbol)` marks affected records invalid.
- `IncludeAnalyzerMemoizingNode`:
  - `master_cache`: top-level cache keyed by `(currdir_idx, quote_dirs, angle_dirs)`
  - `_InitializeAllCachesMemoizing()`
  - `RunAlgorithm(filepath_resolved_pair, filepath_real_idx)`
  - `FindNode(...)`
  - `_CalculateIncludeClosureExceptSystem(node, include_closure)`

## Control Flow
`RunAlgorithm()` prepares the include-configuration cache, injects command-line `-D` macros into the symbol table, seeds the graph with the resolved translation-unit node, and then extracts the non-system closure from the reachable subgraph.

`FindNode()` is the core routine:
1. Build a cache key from the unresolved form plus resolution mode and possibly file directory.
2. Reuse a cached node if its support record is still valid.
3. Otherwise resolve the include path according to quote, angle, next, or already-resolved semantics.
4. Mirror the path if this resolved pair has not yet been mirrored for the current cwd.
5. Create a node early to break cycles.
6. For `NEXT`, build a dummy node whose children are all successful resolutions across quote dirs.
7. For real files, compute the file-directory indices, attempt post-resolution reuse by `(realpath_idx, file_dir_realpath_idx)`, and, on a miss, parse the file.
8. Recurse through quote includes, angle includes, computed includes via `macro_eval.ResolveExpr()`, and `include_next` includes, merging child support and directly referenced symbols into the node’s support record.
9. `_CalculateIncludeClosureExceptSystem()` then performs an iterative graph walk, filters out system headers, and stores absolute-name aliases for files reached through absolute search directories.

## Dependencies
- Local modules: `basics`, `macro_eval`, `parse_file`, `statistics`, `include_analyzer`
- Stdlib: `os`

## Integration Points
- This is the concrete analyzer instantiated by `include_server._SetUp()`.
- It relies on `parse_file.ParseFile` for direct-include discovery and macro-table updates.
- It relies on `macro_eval.ResolveExpr()` for computed includes.
- It uses the cache objects and filesystem mirroring inherited from `IncludeAnalyzer`.

## Risks
- The file header itself notes that computed-includes soundness checks around node reuse are incomplete.
- Memoization correctness depends on support-set invalidation; if a computed include depends on a symbol not captured in support, stale nodes can be reused.
- The graph can contain cycles intentionally; correctness depends on early node insertion and the secondary realpath/filedir memoization key.
- Command-line `-D` processing silently ignores malformed split results rather than surfacing parser errors.

## Test/Build Signals
- `include_analyzer_memoizing_node_test.py` directly checks closure extraction from a handcrafted cyclic graph and validates a real distcc command-line scenario.
- `include_analyzer_test.py` is the broader integration suite for caching reuse, recomputation after `-D` changes, `#include_next`, symlink traversal, and stat resets.
- Because this is the analyzer selected by `include_server.py`, server-level tests also serve as build signals for this module.
