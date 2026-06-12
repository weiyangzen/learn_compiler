# Research: sources/gcc/gcc/gimple-range-edge.cc

## Purpose
This file implements control-flow-local edge range discovery. It determines whether a basic block ends in a supported conditional or switch, computes the range imposed by a selected outgoing edge, and memoizes switch-derived edge ranges so repeated queries stay cheap.

## Important APIs/Data Structures
`gimple_outgoing_range_stmt_p` inspects the last non-debug statement of a block and returns it only if it is a supported `gcond` or a `gswitch`. This is the gateway used by downstream range code.

`gcond_edge_range` maps `EDGE_TRUE_VALUE` and `EDGE_FALSE_VALUE` to the canonical boolean true/false ranges.

`gimple_outgoing_range` owns three key fields: `m_max_edges` for switch throttling, `m_edge_table` for cached per-edge `vrange_storage *`, and `m_range_allocator` for switch-range storage. The central methods are `switch_edge_range`, `calc_switch_ranges`, and `edge_range_p`.

## Control Flow
The main query path is `gimple_outgoing_range::edge_range_p`. It immediately rejects single-successor blocks. It then asks `gimple_outgoing_range_stmt_p` for the controlling statement.

If the statement is a `gcond`, the code returns `[1,1]` or `[0,0]` using `gcond_edge_range`.

If it is a `gswitch`, the method first enforces the configured switch limit. `switch_edge_range` then handles the actual computation. On first use, it allocates the hash table and range allocator, checks a known type-precision hazard for Ada switches, and calls `calc_switch_ranges` if the edge is uncached.

`calc_switch_ranges` walks every non-default label, constructs the label interval, unions repeated destinations, and subtracts label intervals from a running default range. After all labels are processed, it stores the computed default-edge range as well.

## Dependencies
The file relies on GIMPLE/CFG support, `value-range-storage.h` for persistent cached ranges, and the generic `gimple-range-op` support to decide whether a terminating condition is range-capable. It also touches RTL-expansion state via `currently_expanding_to_rtl`.

## Integration Points
This logic is the control-flow primitive used by higher-level edge analyzers. `gori_compute` subclasses `gimple_outgoing_range` and reuses this file's `edge_range_p(irange &, edge)` as the first step before solving for arbitrary operands or exported SSA names.

The switch cache is also an integration point: downstream passes do not need to re-evaluate all switch cases once one edge has forced the cache to materialize.

## Risks
The file intentionally bails out in several scenarios. Large switches can be ignored for performance. Mixed-precision switch labels are rejected because of a historical Ada trap case. During RTL expansion the default edge may already have been deleted, so callers cannot assume the CFG is stable. These choices preserve safety but reduce precision.

The cached switch representation is also edge-based, so if the switch CFG changes after caching, stale entries would be dangerous. The implementation assumes normal GCC pass discipline rather than self-healing invalidation.

## Test/Build Signals
There are explicit assertions around edge kinds and switch cache expectations, plus a reference to GCC PR 87798 and expansion-time behavior. That suggests maintenance is driven by bug-regression coverage in the GCC testsuite. There are no local self-tests in the file; correctness is expected to surface through range-propagation and branch-optimization regressions.
