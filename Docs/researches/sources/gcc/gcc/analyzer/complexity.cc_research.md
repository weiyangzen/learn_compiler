# Research: sources/gcc/gcc/analyzer/complexity.cc

## Purpose

`complexity.cc` implements the arithmetic behind the analyzer's structural complexity metric for symbolic values and regions. It turns the abstract `complexity` contract from `complexity.h` into concrete aggregation rules used to bound recursive symbolic object growth.

## Important APIs/Data Structures

- `complexity::complexity(const region *reg)` creates the complexity of a new wrapper node around an existing `region`.
- `complexity::complexity(const svalue *sval)` does the same for an existing `svalue`.
- `complexity::from_pair(const complexity &c1, const complexity &c2)` combines two child complexities:
  - node count is `c1 + c2 + 1`
  - depth is `max(c1.depth, c2.depth) + 1`
- `complexity::from_vec_svalue(const vec<const svalue *> &vec)` generalizes the same idea across a vector of child symbolic values.

## Control Flow

The file is small and linear:

- Unary constructors fetch `get_complexity()` from the referenced child object and add one node and one depth level for the newly created parent.
- `from_pair` performs constant-time aggregation over two already-summarized child complexities.
- `from_vec_svalue` iterates over every child `svalue`, accumulating total node count and tracking the maximum child depth, then adds one for the parent node.
- The whole file is compiled only under `#if ENABLE_ANALYZER`, matching the analyzer feature gate.

## Dependencies

- Includes `analyzer/common.h` for the analyzer-wide base environment.
- Includes `analyzer/complexity.h` for the public struct definition.
- Includes `analyzer/svalue.h` and `analyzer/region.h` for `get_complexity()` on child objects.
- Also includes several analyzer headers (`analyzer-logging.h`, `call-string.h`, `program-point.h`, `store.h`) and GCC infrastructure headers, though this translation unit's active logic uses only a small subset of that surface.

## Integration Points

- New symbolic object constructors elsewhere in the analyzer can reuse these functions to maintain cached complexity metadata cheaply.
- The formulas assume `region` and `svalue` objects expose stable `get_complexity()` summaries, making this file part of the analyzer's object interning and recursion-control strategy.
- Any heuristic or parameter that limits symbolic structure growth will ultimately depend on these measurements being monotonic and consistent.

## Risks

- The implementation treats child summaries as authoritative. If upstream objects underreport complexity, the analyzer can still grow pathological structures.
- Shared substructure is counted repeatedly because the metric is tree-oriented, not DAG-aware. That is conservative for bounding growth but can overestimate complexity.
- The file has no local assertions or tests, so formula regressions would only surface through downstream analyzer behavior.

## Test/Build Signals

- There are no selftests in this file.
- Compilation is guarded by `ENABLE_ANALYZER`, so analyzer-disabled builds exclude it entirely.
- The implementation is deterministic and side-effect free, which makes it low-risk to compile but entirely dependent on higher-level analyzer tests for behavioral validation.
