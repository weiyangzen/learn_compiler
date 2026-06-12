# Research: sources/gcc/gcc/digraph.cc

## Purpose
`digraph.cc` is a selftest-focused companion to the generic digraph templates. It does not implement the generic graph algorithms themselves; instead, it instantiates lightweight test graph types and validates dumping and shortest-path behavior when GCC is built with checking enabled.

## Important APIs/Data Structures
- `test_graph_traits` defines the template bindings for `dnode`, `dedge`, `digraph`, and `cluster`.
- `test_node`, `test_edge`, and `test_graph` are minimal concrete graph types for selftests.
- `test_path` is the path accumulator used by `shortest_paths<...>`.
- Selftest entry points are `test_dump_to_dot`, `test_shortest_paths`, and the exported `selftest::digraph_cc_tests()`.

## Control Flow
- `test_dump_to_dot` constructs a two-node graph, dumps it to a `pretty_printer`, and asserts that the emitted dot text contains the expected edge.
- `test_shortest_paths` builds a small directed test graph, then exercises `shortest_paths` from several origins and in reverse-target mode, asserting exact edge sequences for each computed path.
- The whole file is compiled only under `#if CHECKING_P`; `digraph_cc_tests()` runs both tests.

## Dependencies
- Depends on the template declarations in `digraph.h`.
- Pulls in `shortest-paths.h` to exercise graph traversal logic provided elsewhere.
- Uses `selftest.h` assertion helpers and `pretty_printer` infrastructure.

## Integration Points
- Supplies regression coverage for the generic digraph framework and the shortest-path helper without introducing production graph types.
- Acts as a build-time verification point for graph dumping APIs such as `dump_dot_to_pp`.

## Risks
- Coverage is intentionally narrow: the tests check basic graph wiring and path recovery, but they do not stress clustering, mutation operations such as `set_dest`, or I/O failure handling.
- The file defines an empty `test_cluster`; cluster-specific behavior is therefore untested here.

## Test/Build Signals
- This file is itself the test signal. `digraph_cc_tests()` exercises dot dumping and shortest-path computation.
- Because it is guarded by `CHECKING_P`, some regressions may only appear in checking-enabled builds.
