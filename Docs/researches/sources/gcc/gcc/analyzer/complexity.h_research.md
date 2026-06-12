# Research: sources/gcc/gcc/analyzer/complexity.h

## Purpose

`complexity.h` defines the analyzer's compact metric for bounding structural growth of symbolic values (`svalue`) and memory regions (`region`). Its role is defensive: measure tree size and depth so the analyzer can cap recursively expanding symbolic structures before they turn into infinite or impractical state growth.

## Important APIs/Data Structures

- `struct complexity` is the sole public data structure in this header.
- `m_num_nodes` records total tree nodes reachable from the entity, including the entity itself.
- `m_max_depth` records maximum nesting depth, again including the entity itself.
- Constructors:
  - `complexity(unsigned num_nodes, unsigned max_depth)` builds an explicit metric.
  - `complexity(const region *reg)` and `complexity(const svalue *sval)` are declared here and implemented in `complexity.cc` to derive a new node's complexity from an existing child object.
- Static combinators:
  - `from_pair(const complexity &c1, const complexity &c2)` combines two child metrics plus one parent node.
  - `from_vec_svalue(const vec<const svalue *> &vec)` folds over an arbitrary vector of child symbolic values.

## Control Flow

The header itself is declarative. Its control-flow contribution is architectural rather than executable:

- Construction paths encode three aggregation patterns: explicit values, unary parent-child wrapping, and multi-child aggregation.
- The layout makes complexity accumulation compositional, so callers can derive metrics during object creation without bespoke traversal logic in every subclass.
- Because the struct is plain and public, downstream code can compare or threshold complexity fields directly after construction.

## Dependencies

- The type depends on analyzer concepts `region` and `svalue`, which are declared elsewhere and intentionally only referenced by pointer here.
- `from_vec_svalue` depends on GCC's `vec<const svalue *>` container abstraction.
- Namespace placement under `ana` aligns it with the analyzer's symbolic-memory and constraint infrastructure.

## Integration Points

- `region` and `svalue` implementations are expected to expose `get_complexity()` so these constructors can extend existing measurements.
- Any analyzer factory that creates composite symbolic objects can use `complexity` to update cached size/depth metadata at construction time.
- This header pairs directly with `complexity.cc`, which provides the actual aggregation formulas.

## Risks

- The metric is intentionally lossy: node count and max depth are cheap to compute, but they do not capture sharing, semantic difficulty, or solver cost.
- Public mutable fields mean callers can bypass intended construction patterns and create inconsistent metrics unless they are disciplined.
- The interface assumes child objects already maintain valid complexity summaries; stale or incorrect cached values would propagate through all future aggregates.

## Test/Build Signals

- This header contains no selftests or assertions of its own.
- Its simplicity lowers compile-time risk, but correctness depends on consumers and on the formulas implemented in `complexity.cc`.
- Build integration is lightweight: only declarations live here, so ODR-sensitive behavior is confined to the corresponding `.cc` file.
