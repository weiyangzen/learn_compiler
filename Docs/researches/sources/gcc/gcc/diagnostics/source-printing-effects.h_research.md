# Research: sources/gcc/gcc/diagnostics/source-printing-effects.h

## Purpose
`source-printing-effects.h` declares small abstractions for adding visual effects to source-code quotations in diagnostics, especially effects that connect labels across ranges such as control-flow links in inline execution paths.

## Important APIs/Data Structures
- `label_effects`: abstract interface exposing `has_in_edge(unsigned)` and `has_out_edge(unsigned)` for per-range visual-link decisions.
- `source_effect_info`: mutable state bundle carrying `m_leading_in_edge_column` and `m_trailing_out_edge_column`.

## Control Flow
- Consumers query `label_effects` while rendering ranges and use `source_effect_info` to remember whether a run of source lines begins or ends with a connecting edge.
- The file is declaration-only; actual rendering logic and effect computation live elsewhere in the diagnostics subsystem.

## Dependencies
- The header is intentionally lightweight and relies only on core diagnostics types supplied by includers.

## Integration Points
- Ties naturally to source-printing code and to path/event-link rendering options declared in `source-printing-options.h`.
- The abstraction matches the path subsystem's notion of connected events, even though this file itself does not mention paths directly.

## Risks
- The interface is very narrow, so richer visual effects would require extension or parallel side channels.
- Because implementations are elsewhere, this subset cannot verify how edge columns are computed or reset across multi-line source runs.

## Test/Build Signals
- No local tests or implementation are present here.
- The small, pure-virtual API suggests correctness is mainly validated by higher-level source-printing selftests.
