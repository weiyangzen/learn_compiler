# Research: sources/gcc/gcc/prime-paths.cc

## Purpose
This file implements GCC's prime-path discovery algorithm for `-fpath-coverage` and gcov-style path coverage analysis. It computes maximal simple paths in a CFG, using SCC decomposition plus trie-based redundancy elimination to keep path generation tractable on realistic functions.

## Important APIs/Data Structures
- Global limit helpers:
  - `limit_reset`, `limit_checked_add`, `limit_exceed_p` maintain a heuristic path-explosion budget via `approx_limit`.
- RAII wrappers:
  - `auto_graph`, `auto_sbitmap_vector`, `auto_vec_vec`, `auto_vec_vec_vec` ensure graph, bitmap, and nested vector cleanup across early returns.
- Trie implementation:
  - `struct trie_node` stores successor maps with a 2-entry inline fast path and a heap-backed `vec<xpair>` fallback.
  - Flags `endofpath`, `inserted`, and `heaped` encode path semantics and storage mode.
  - `struct trie` stores path sets with operations `insert`, `hard_insert`, `insert_suffix`, `insert_with_suffix`, `merge`, and lexicographic iterators.
  - `trie::iter` performs explicit-stack DFS traversal with three traversal modes: prime paths, prefix-until-limit, and all suffix paths.
- Graph helpers:
  - `edge_p`, `cycle_p`, `build_ccfg`, `disconnect_sccs`, `scc_entry_vertex_p`, `scc_exit_vertex_p`, `edge_matrix`.
- Algorithm stages:
  - `simple_paths` / `simple_paths1`
  - `scc_entry_exit_paths`, `scc_exit_paths`, `scc_entry_paths`
  - `cfg_complete_prime_paths`, `scc_exit_prime_paths`, `scc_entry_prime_paths`
  - Top-level `prime_paths(struct graph *cfg, size_t pathlimit)`

## Control Flow
`prime_paths` is the orchestration entry point. It first computes SCC ids with `graphds_scc`, builds two derived graphs, and creates an adjacency bit-matrix for fast edge checks.

The disconnected-SCC graph is used to enumerate simple paths internal to each SCC. For each SCC, the code runs DFS from each member vertex with `simple_paths`, inserts the results into a trie, converts them to vectors, and uses the path-limit heuristic to abort on explosion.

The SCC metadata is then split into three categories:
- entry-to-exit paths inside each SCC (`scc_entry_exit_paths`),
- entry paths starting at SCC entry vertices (`scc_entry_paths`),
- exit paths ending at SCC exit vertices (`scc_exit_paths`).

Separately, the SCC condensation graph (`ccfg`) is traversed to find prime paths between SCCs. `cfg_complete_prime_paths` composes those SCC-level prime paths back into concrete CFG paths by splicing SCC entry/exit subpaths while checking actual edge connectivity through the bitmap matrix.

Two additional composition passes extend those complete entry-to-exit paths:
- `scc_exit_prime_paths` prepends intra-SCC exit prefixes to complete paths that leave the SCC.
- `scc_entry_prime_paths` appends intra-SCC entry suffixes to complete/exit prime paths that enter an SCC through a particular entry vertex.

Finally, `merge` chooses the largest of the complete/entry/exit tries as the merge destination, folds the others into it, then inserts the SCC-internal prime paths. The merged trie is returned as lexicographically sorted vectors unless the budget was exceeded, in which case `prime_paths` returns `{}`.

## Dependencies
- Includes GCC graph and container support: `sbitmap.h`, `vec.h`, `graphds.h`, `obstack.h`.
- Relies on SCC annotations written into `graph->vertices[i].component` by `graphds_scc`.
- Uses `selftest.h` extensively for algorithm validation.

## Integration Points
- Top-level `prime_paths` is the externally relevant API for path-coverage consumers.
- The returned lexicographic order is not incidental; later coverage instrumentation relies on stable path indexing.
- The implementation is coupled to GCC's graph representation (`struct graph`, linked successor/pred lists, SCC component fields).

## Risks
- Path explosion is the dominant operational risk; the file uses an approximate global budget rather than exact counting, so early termination is heuristic by design.
- The trie is performance-critical and manually optimized; the inline/far union and `inserted`/`endofpath` semantics are subtle and easy to break during maintenance.
- SCC composition logic depends on graph shape assumptions from the referenced algorithm paper, but the comments already note cases where the paper is incomplete or misleading.
- Returning `{}` for limit exhaustion conflates "no prime paths" with "gave up" unless callers already know the contract.

## Test/Build Signals
- The file contains a substantial selftest suite under `CHECKING_P`, including:
  - full-algorithm validation on a binary-search CFG,
  - SCC condensation and component-splitting checks,
  - isolated tests for SCC internal paths, entry/exit path helpers, complete prime paths, entry prime paths, exit prime paths, and singleton graphs.
- `path_coverage_cc_tests()` aggregates these tests after resetting the limit budget, providing strong local regression coverage for this algorithm.
