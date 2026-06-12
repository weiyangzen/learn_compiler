# Research: sources/coccinelle/parsing_c/lexer_parser.mli

## Purpose
This interface publishes the parser-side lexer state contract: typedef control, scoped identifier storage, error-recovery snapshots, and context stack operations.

## Important APIs/Data Structures
- Typedef controls: `enable_typedef`, `disable_typedef`, `is_enabled_typedef`, `is_typedef`.
- K&R controls: `is_kr_possible`, `kr_impossible`.
- Scoped state: `identkind`, `_typedef`, `_old_state`, `new_scope`, `del_scope`, `add_ident`, `add_typedef`, `add_typedef_root`.
- Recovery helpers: `lexer_reset_typedef`, `save_typedef_state`, `restore_typedef_state`.
- Context tracking: `context`, `lexer_hint`, `_lexer_hint`, `current_context`, `push_context`, `pop_context`, `default_hint`, `is_top_or_struct`.

## Control Flow
- The exposed functions imply a lifecycle of reset -> parse with scoped updates -> optional snapshot/restore on failure.
- Context APIs make parser state observable to later token heuristics.

## Dependencies
- References `Common.scoped_h_env` and `Ast_c.info`.
- The interface intentionally leaks some internal refs (`_typedef`, `_old_state`, `_lexer_hint`), indicating callers depend on direct shared-state access.

## Integration Points
- `parse_c.ml` and `parsing_hacks.ml` are tightly coupled to this contract because they need live typedef and context information.
- Any parser rule implementation that manipulates scopes must stay aligned with this interface.

## Risks
- Exposing mutable refs makes the contract powerful but brittle; external code can bypass invariants.
- The public/private comment above `identkind` and `_typedef` shows these are effectively internal details that became part of the API.

## Test/Build Signals
- The `.mli` gives compile-time visibility into all shared-state hooks required by the parser.
- No validation helpers are provided, so misuse would surface only in parse behavior.
