# Research: sources/coccinelle/parsing_c/lexer_parser.ml

## Purpose
This module is the mutable bridge between lexer and parser for typedef ambiguity and parser context tracking. It stores scoped identifier kinds, temporary parser hints, and recovery snapshots so token classification can depend on syntactic context.

## Important APIs/Data Structures
- `_handle_typedef`, `_always_look_typedef`: flags controlling typedef interpretation.
- `identkind = TypeDefI | IdentI`: scoped name classification.
- `_typedef`: `Common.scoped_h_env` holding visible identifier kinds.
- `_old_state`: snapshot used for error-recovery rollback.
- `context`: parsing contexts such as `InTopLevel`, `InFunction`, `InStruct`, and `InParameter`.
- `lexer_hint` with mutable `context_stack`.

## Control Flow
- `enable_typedef`, `disable_typedef`, and `is_typedef` determine whether a seen identifier should be promoted to `TypedefIdent`.
- `new_scope`, `del_scope`, `add_typedef`, and `add_ident` update scoped environments as the parser moves through declarations.
- `save_typedef_state` and `restore_typedef_state` capture and restore state around parse attempts.
- `lexer_reset_typedef` resets typedef flags, K&R state, saved typedef environments, and context hints before a fresh parse.

## Dependencies
- Uses `Common.scoped_h_env`, `Flag_parsing_c`, and `Ast_c.info`.
- The implementation is intentionally stateful and shared globally.

## Integration Points
- `parse_c.ml` resets this module before parsing, saves/restores state around parser failures, and consults `is_typedef` while building token streams.
- `parsing_hacks.ml` reads and mutates context via `current_context`, `push_context`, and `pop_context`.

## Risks
- The module is explicitly non-reentrant because all state is global.
- Misordered scope pushes/pops or failure to restore state after an exception can corrupt later parses.
- `add_typedef_root` behaves differently depending on flags and whether tokens are expanded, so inferred typedefs are heuristic rather than purely syntactic.

## Test/Build Signals
- The file includes detailed comments about the motivating ambiguity cases, which are the main design signal.
- There are no direct tests; correctness is indirectly exercised through parser success and error recovery.
