# Research: sources/gcc/gcc/gimple-range-edge.h

## Purpose
This header defines the basic API for deriving ranges directly from outgoing CFG edges. Its role is narrower than full GORI: it answers what a branch itself forces on an edge, especially for `GIMPLE_COND` and `GIMPLE_SWITCH`, and provides the abstraction that higher-level edge range code builds on.

## Important APIs/Data Structures
The main type is `gimple_outgoing_range`. Its public API centers on `edge_range_p(irange &, edge)` and `set_switch_limit`. The class also offers virtual hooks for richer consumers: `edge_range_p(vrange &, edge, tree, range_query &)`, `has_edge_range_p`, `dump`, and `compute_operand_range`. Those defaults return false, letting subclasses such as GORI extend the model.

Two free helpers round out the interface. `gimple_outgoing_range_stmt_p` returns the terminating branch statement for a block if that branch can produce range information. `gcond_edge_range` converts a true/false conditional edge into the canonical boolean range.

## Control Flow
The API is meant to be queried per edge. A client asks `edge_range_p`, the implementation locates the block terminator, recognizes conditionals or switches, and returns the branch-implied range. For switches, the header signals a lazy whole-switch analysis: the first request computes all switch edge ranges and caches them for future reuse.

## Dependencies
The abstraction depends on GCC CFG objects (`edge`, `basic_block`), GIMPLE statements, range storage, and `range_query` for derived implementations. The header does not own the full operand reasoning stack, but it is designed to be inherited by classes that do.

## Integration Points
This is the base class for GORI-style reasoning. `ranger_cache` and other range-query users can use the simple `irange` API for control-flow facts, while subclasses can override the richer virtual methods to answer per-name edge questions or backward operand calculations.

## Risks
The switch policy is intentionally heuristic. The documented `switch_limit` can disable switch processing entirely or cap it for performance reasons, so callers must tolerate "no range" answers even when a switch is semantically informative. The header also makes clear that edge-only reasoning is separate from cumulative path reasoning; clients that confuse those concepts may overinterpret the returned range.

## Test/Build Signals
This file is a low-level interface shared by GORI and cache code, so any signature change propagates widely. The documented switch caching behavior and virtual extension points are strong signals that runtime validation happens through integration with ranger dumps and CFG-sensitive tests rather than through isolated unit tests.
