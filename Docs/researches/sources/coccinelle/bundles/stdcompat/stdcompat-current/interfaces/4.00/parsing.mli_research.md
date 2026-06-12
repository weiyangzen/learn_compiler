# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.00/parsing.mli

## Purpose
This file captures the OCaml 4.00 public interface for `parsing` inside `stdcompat`. Its role is to pin parser or lexer runtime support so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `symbol_start`, `symbol_end`, `rhs_start`, `rhs_end`, `symbol_start_pos`, `symbol_end_pos`, `rhs_start_pos`, `rhs_end_pos`, `clear_parser`, `set_trace`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val symbol_start : unit -> int`
- `val symbol_end : unit -> int`
- `val rhs_start : int -> int`
- `val rhs_end : int -> int`
- `val symbol_start_pos : unit -> Lexing.position`
- `val symbol_end_pos : unit -> Lexing.position`
- `val rhs_start_pos : int -> Lexing.position`
- `val rhs_end_pos : int -> Lexing.position`
- `val clear_parser : unit -> unit`
- `val set_trace : bool -> bool`
- `val yyparse : parse_tables -> int -> (Lexing.lexbuf -> 'a) -> Lexing.lexbuf -> 'b`
- `val peek_val : parser_env -> int -> 'a`
- `val is_current_lookahead : 'a -> bool`
- `val parse_error : string -> unit`

Key type definitions include `type parser_env`, `type parse_tables`; exception contracts such as `Parse_error`, `YYexit`.

Representative type/module entries:
- `type parser_env`
- `type parse_tables = { actions: (parser_env -> Obj.t) array ; transl_const: int array ; transl_block: int array ; lhs: string ; len: string ; defred: string ; dgoto: string ; sindex: string ; rindex: string ; gindex: string ; tablesize: int ; table: string ; check: string ; error_function: string -> unit ; names_const: string ; names_block: string }`
- `exception Parse_error`
- `exception YYexit of Obj.t`

## Control Flow
The main execution path is incremental consumption of tokens or stream items. State advances through parser/lexer buffers or lazy stream nodes, with exceptional exits used to signal parse failure, empty streams, or generated parser termination.

## Dependencies
`Lexing`, `Obj`

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. Type references show direct coupling to `Lexing`, `Obj`.

## Risks
Key risks include multiple APIs signal failure by exception, so wrappers must preserve raising behavior and edge-case messages; stateful parser/formatter entry points are sensitive to malformed inputs, partial buffers, and callback side effects.

## Test/Build Signals
The path under `interfaces/4.00` is itself a build signal: this file is meant to mirror the OCaml 4.00 signature surface for `stdcompat`. Parser/formatter modules benefit from signature-level compile tests using typed format strings or lexing/parsing buffers. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
