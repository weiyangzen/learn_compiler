# Research: sources/gcc/gcc/ipa-modref-tree.cc

## Purpose

`ipa-modref-tree.cc` implements the concrete operations behind GCC's modref summary tree. It manages merging and collapsing of summarized memory accesses, streams access nodes through LTO, reconstructs `ao_ref` views for alias queries, provides GGC/PCH marking helpers for templated tree nodes, and includes checking-only selftests for the tree's bounded-precision behavior.

## Important APIs and Data Structures

- Core access-node operations on `modref_access_node`:
  - `operator==`
  - `contains`
  - `update`
  - `merge`
  - `closer_pair_p`
  - `forced_merge`
  - `update2`
  - `combined_offsets`
  - `try_merge_with`
  - `stream_out`
  - `stream_in`
  - `range_info_useful_p`
  - `dump`
  - `get_call_arg`
  - `get_ao_ref`
  - `insert_kill`
- Checking/selftest coverage:
  - `selftest::test_insert_search_collapse`
  - `selftest::test_merge`
  - `ipa_modref_tree_cc_tests`
- GC/PCH hooks for templated structures:
  - `gt_ggc_mx(modref_tree<...>)`
  - `gt_ggc_mx(modref_base_node<...>)`
  - `gt_ggc_mx(modref_ref_node<...>)`
  - no-op `gt_pch_nx(...)` stubs

## Control Flow

- Access comparison and containment:
  - `operator==` compares parameter identity, optional parameter offset, and range information only when that information is meaningful.
  - `contains` decides whether one summarized access safely subsumes another, normalizing parameter-relative offsets when needed.
- Precision-preserving merge path:
  - `merge` is the preferred combine operation used when two accesses can be joined without losing information.
  - It first validates parameter compatibility, computes combined offsets, and then attempts interval extension or size weakening only when the resulting record remains conservative.
  - `update` and `update2` perform the actual state mutation, including bounded-adjustment tracking so iterative dataflow still converges.
- Precision-losing fallback path:
  - `forced_merge` is used when information must be combined even though perfect precision cannot be retained.
  - It may erase parameter identity or widen ranges after asserting that simple containment or exact merge already failed.
  - `closer_pair_p` helps choose which pair of accesses to merge when bounded containers need to reduce precision.
- Serialization/query helpers:
  - `stream_out` writes parameter/range metadata into an LTO output block.
  - `stream_in` reconstructs a `modref_access_node` from an LTO input block.
  - `get_call_arg` resolves the summarized parameter reference against a specific `gcall`.
  - `get_ao_ref` converts the summarized access into an `ao_ref` suitable for alias-analysis queries.
- Kill-set support:
  - `insert_kill` maintains a bounded vector of killable accesses, using the opposite conservatism from normal modref insertion: if precision is lost, the kill must be dropped rather than generalized.
- Selftest path:
  - Under `CHECKING_P`, `ipa_modref_tree_cc_tests` runs `test_insert_search_collapse` and `test_merge`.
  - These tests validate base/ref insertion, collapse behavior when limits are exceeded, and merge results under bounded base/ref capacities.
- GC support:
  - The bottom of the file defines explicit GGC marking functions for the templated tree structures because the header allocates them with no-destructor GGC helpers and relies on custom traversal.

## Dependencies

- Core dependencies:
  - `ipa-modref-tree.h`
  - `tree.h`
  - `gimple.h`
  - `cgraph.h`
- Alias and reference reconstruction:
  - `tree-ssa-alias.h`
  - `ao_ref`
- LTO/tree streaming support:
  - `tree-streamer.h`
- Validation support:
  - `selftest.h`
- Uses backend/coretypes support for `poly_int64`, `known_*` predicates, and GCC GC helpers.

## Integration Points

- Provides the method bodies for the template/data declarations in `ipa-modref-tree.h`; the broader modref pass uses those APIs to maintain per-function load/store summaries.
- `stream_out`/`stream_in` connect modref summaries to LTO serialization.
- `get_ao_ref` lets call-site reasoning convert summary nodes back into alias-analysis references when checking whether a call may clobber a specific memory access.
- GGC hooks integrate the template-heavy data structure with GCC garbage collection and precompiled-header machinery.

## Risks

- The semantics of `modref_access_node` are intentionally conservative and heavily conditional on whether range or parameter-offset info is considered useful. Small logic changes in `contains` or `merge` can silently flip may-alias answers.
- The adjustment counter in `update` is a convergence safeguard. If its thresholds or clearing behavior drift, iterative summary propagation can either lose too much precision or fail to stabilize cleanly.
- Kill handling is deliberately asymmetric with normal insertion. Reusing the wrong merge intuition here would make dead-store reasoning unsound.
- LTO serialization must remain bit-for-bit aligned with the header-level structure semantics. Any mismatch between `stream_out` and `stream_in` would corrupt cross-TU modref summaries.

## Test/Build Signals

- Strong checking-build coverage exists in this file:
  - `CHECKING_P` selftests for insertion, search, collapse, and merge behavior
  - `ASSERT_*` macros in the selftest namespace
- Runtime validation also uses:
  - `gcc_checking_assert`
  - `gcc_assert`
  - `gcc_unreachable`
- Dump-related diagnostics appear indirectly through `dump_file` messages emitted by shared tree operations such as adjustment-limit or collapse cases.
- GC/PCH support functions are another build signal: if the templated structure layout changes, these manual traversal functions must stay in sync or GCC memory management will break.
