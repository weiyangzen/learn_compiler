# Research: sources/gcc/gcc/diagnostics/counters.h

## Purpose
Defines the small per-kind counter aggregate used to summarize diagnostics such as “3 errors and 1 warning” and to transfer counts between a live context and diagnostic buffers.

## Important APIs/Data Structures
`diagnostics::counters` stores `m_count_for_kind` indexed by `diagnostics::kind`. Public methods are the constructor, `dump`, `get_count`, `move_to`, and `clear`.

## Control Flow
Contexts and buffers increment raw array slots while accepting diagnostics. `move_to` accumulates one counter set into another and clears the source, which is useful when flushing buffered diagnostics back into the main context. `dump` emits only non-zero counts for debug inspection.

## Dependencies
Depends on `diagnostics/kinds.h` and `FILE *` dumping helpers implemented in `context.cc`.

## Integration Points
Embedded directly in `diagnostics::context` and `diagnostics::buffer`. `context.cc` provides the implementation and increments the counters during `report_diagnostic`.

## Risks
Array indexing assumes enum stability and correct casting to `size_t`. Because counting logic sometimes remaps `warning` promoted to `error` into `werror`, callers must understand that “kind counted” is not always identical to the final emitted severity.

## Test/Build Signals
No dedicated tests here, but the implementation in `context.cc` is simple and exercised indirectly by virtually all diagnostics tests and by context dumps.
