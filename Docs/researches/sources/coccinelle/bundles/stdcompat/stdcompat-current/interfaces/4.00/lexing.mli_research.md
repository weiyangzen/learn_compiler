# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.00/lexing.mli

## Purpose
This file captures the OCaml 4.00 public interface for `lexing` inside `stdcompat`. Its role is to pin parser or lexer runtime support so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `dummy_pos`, `from_channel`, `from_string`, `from_function`, `lexeme`, `lexeme_char`, `lexeme_start`, `lexeme_end`, `lexeme_start_p`, `lexeme_end_p`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val dummy_pos : position`
- `val from_channel : in_channel -> lexbuf`
- `val from_string : string -> lexbuf`
- `val from_function : (string -> int -> int) -> lexbuf`
- `val lexeme : lexbuf -> string`
- `val lexeme_char : lexbuf -> int -> char`
- `val lexeme_start : lexbuf -> int`
- `val lexeme_end : lexbuf -> int`
- `val lexeme_start_p : lexbuf -> position`
- `val lexeme_end_p : lexbuf -> position`
- `val new_line : lexbuf -> unit`
- `val flush_input : lexbuf -> unit`
- `val sub_lexeme : lexbuf -> int -> int -> string`
- `val sub_lexeme_opt : lexbuf -> int -> int -> string option`
- `val sub_lexeme_char : lexbuf -> int -> char`
- `val sub_lexeme_char_opt : lexbuf -> int -> char option`
- `val engine : lex_tables -> int -> lexbuf -> int`
- `val new_engine : lex_tables -> int -> lexbuf -> int`

Key type definitions include `type position`, `type lexbuf`, `type lex_tables`.

Representative type/module entries:
- `type position = { pos_fname: string ; pos_lnum: int ; pos_bol: int ; pos_cnum: int }`
- `type lexbuf = { refill_buff: lexbuf -> unit ; mutable lex_buffer: string ; mutable lex_buffer_len: int ; mutable lex_abs_pos: int ; mutable lex_start_pos: int ; mutable lex_curr_pos: int ; mutable lex_last_pos: int ; mutable lex_last_action: int ; mutable lex_eof_reached: bool ; mutable lex_mem: int array ; mutable lex_start_p: position ; mutable lex_curr_p: position }`
- `type lex_tables = { lex_base: string ; lex_backtrk: string ; lex_default: string ; lex_trans: string ; lex_check: string ; lex_base_code: string ; lex_backtrk_code: string ; lex_default_code: string ; lex_trans_code: string ; lex_check_code: string ; lex_code: string }`

## Control Flow
The main execution path is incremental consumption of tokens or stream items. State advances through parser/lexer buffers or lazy stream nodes, with exceptional exits used to signal parse failure, empty streams, or generated parser termination.

## Dependencies
No explicit capitalized module references appear in the interface text; dependencies are mostly built-in types and runtime conventions.

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls.

## Risks
Key risks include stateful parser/formatter entry points are sensitive to malformed inputs, partial buffers, and callback side effects.

## Test/Build Signals
The path under `interfaces/4.00` is itself a build signal: this file is meant to mirror the OCaml 4.00 signature surface for `stdcompat`. Parser/formatter modules benefit from signature-level compile tests using typed format strings or lexing/parsing buffers. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
