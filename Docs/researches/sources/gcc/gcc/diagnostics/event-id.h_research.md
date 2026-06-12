# Research: sources/gcc/gcc/diagnostics/event-id.h

## Purpose
Defines the compact identifier type used to refer to events within diagnostic paths while keeping the formatting dependency surface small.

## Important APIs/Data Structures
`diagnostic_event_id_t` stores a zero-based event index with `known_p`, `zero_based`, and `one_based` accessors. The header also aliases it as `diagnostics::paths::event_id_t`, defines `thread_id_t` for path threads, and provides `diagnostic_event_id_ptr` for `%@` formatting support.

## Control Flow
Path builders create event IDs with zero-based offsets. Pretty-printing code uses the pointer typedef and `%@` formatter to present them as 1-based values like `(1)`, `(2)`, matching user-facing path numbering.

## Dependencies
Only needs `gcc_assert` and `UNKNOWN_LOCATION`-adjacent GCC basics from the including context. It deliberately avoids pulling in the full diagnostics paths subsystem.

## Integration Points
Referenced by `pretty-print.cc` and diagnostics path code. Keeping the class in the global namespace preserves compatibility with `c-format.cc` behavior from GCC 10 onward.

## Risks
The global-namespace placement is an explicit compatibility compromise. Callers must respect the `known_p` precondition before formatting or accessing indices.

## Test/Build Signals
No local tests. Stability pressure is high because this small header is used specifically to avoid heavier include dependencies in formatting code.
