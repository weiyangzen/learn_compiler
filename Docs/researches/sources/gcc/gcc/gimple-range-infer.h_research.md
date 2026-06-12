# Research: sources/gcc/gcc/gimple-range-infer.h

## Purpose
This header declares ranger's inferred-range subsystem. Unlike direct folds or edge-derived ranges, inferred ranges are side effects attached to uses: facts such as "this pointer is non-null because it was dereferenced" or "an `ASSUME` call constrains this argument" that should refine values on block exit or during later queries.

## Important APIs/Data Structures
`gimple_infer_range` is the summary object for a statement or a single explicit `(name, range)` pair. It exposes `num()`, `name(i)`, and `range(i)` over a small fixed-size record and supports optional use of range-op back-solving through the `use_rangeops` constructor flag.

`infer_range_oracle` is the abstract interface. It defines `add_ranges`, `has_range_p`, and `maybe_adjust_range`, with no-op defaults.

`infer_range_manager` is the concrete implementation. It stores per-basic-block exit-range lists, caches per-name nonzero ranges, optionally follows immediate-use chains on demand, and exposes the oracle interface to the rest of ranger.

Internally the header also declares `exit_range_head`, which groups a block's inferred names bitmap, linked list head, and range count.

## Control Flow
The normal flow is: construct `gimple_infer_range` for a statement, collect any inferred facts, register them through `infer_range_manager::add_ranges`, and later query `has_range_p` or `maybe_adjust_range` when building edge or block-entry ranges. If on-demand scanning is enabled, the manager can discover inferred ranges lazily by walking immediate uses the first time a name is queried.

## Dependencies
This subsystem depends on `range_query`, CFG basic blocks, SSA names, and persistent `vrange` storage. The header documentation also makes clear it interacts with range-op inversion, immediate-use information, and the global range query when no explicit query is supplied.

## Integration Points
`ranger_cache` is the main consumer. It creates an inference oracle, calls `apply_inferred_ranges` during block walks, and consults the oracle when computing exit and dominance-derived ranges. Individual optimization passes can also instantiate `gimple_infer_range` directly if they want side-effect summaries without a full ranger walk.

## Risks
The summary object has a fixed `size_limit` of 10 entries, so unusually inference-heavy statements will be truncated. The optional `use_rangeops` path is explicitly documented as expensive, which means clients must balance precision against compile-time cost. The header also distinguishes between pre-registered ranges and on-demand immediate-use discovery; mixing those modes carelessly can produce surprising latency or precision differences.

## Test/Build Signals
The public comments mention concrete motivating bugs and performance tradeoffs, which signals this subsystem exists because optimizer regressions exposed missing side-effect reasoning. There are no local tests in the header; validation is expected through passes that consume the oracle and through GCC tests exercising nullness and assumption propagation.
