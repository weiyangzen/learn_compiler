# Research: sources/coccinelle/parsing_c/parsing_recovery_c.mli

## Purpose
This interface exposes the parser's token-stream resynchronization helper used after parse failures.

## Important APIs/Data Structures
- `find_next_synchro` takes `next` and `already_passed` token lists and returns a new split point.

## Control Flow
- The signature reflects the recovery model directly: given the unread suffix and the tokens already consumed during the failing parse attempt, find a better restart boundary.

## Dependencies
- Depends only on `Parser_c.token list` at the interface level.

## Integration Points
- `parse_c.ml` is the primary caller during error recovery.
- Any alternate parser loop that wants the same recovery semantics would call this function with its token buffers.

## Risks
- The interface hides the heuristic nature of synchronization, so callers may overestimate determinism.

## Test/Build Signals
- Compile-time shape is minimal and stable.
- No diagnostics or tests are exposed here.
