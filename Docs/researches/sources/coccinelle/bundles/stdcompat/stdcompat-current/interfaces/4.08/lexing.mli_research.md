# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.08/lexing.mli

## Purpose
This interface file declares lexer positions, mutable lexbuf state, and constructors over strings/channels/functions. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type position = { pos_fname: string ; pos_lnum: int ; pos_bol: int ; pos_cnum: int }`; `type lexbuf = { refill_buff: lexbuf -> unit ; mutable lex_buffer: bytes ; mutable lex_buffer_len: int ; mutable lex_abs_pos: int ; mutable l...`; `type lex_tables = { lex_base: string ; lex_backtrk: string ; lex_default: string ; lex_trans: string ; lex_check: string ; lex_base_code: st...`
- Representative exports: `type position = { pos_fname: string ; pos_lnum: int ; pos_bol: int ; pos_cnum: int }`; `val dummy_pos : position`; `type lexbuf = { refill_buff: lexbuf -> unit ; mutable lex_buffer: bytes ; mutable lex_buffer_len: int ; mutable lex_abs_pos: int ; mutable l...`; `val from_channel : ?with_positions:bool -> in_channel -> lexbuf`; `val from_string : ?with_positions:bool -> string -> lexbuf`; `val from_function : ?with_positions:bool -> (bytes -> int -> int) -> lexbuf`; `val with_positions : lexbuf -> bool`; `val lexeme : lexbuf -> string`

## Control Flow
- The interface exposes streaming pipelines: producers feed tokens or elements lazily, consumers advance on demand, and parser/lexer helpers maintain position or parser-engine state between steps.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.08` under `stdcompat-current`
- OCaml input channels
- mutable lexer buffers
- mutable byte buffers
- immutable string values

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.08`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.

## Risks
- Several operations are stateful or side-effecting, so ordering matters and tests should cover mutation, resource lifetimes, and interactions with shared global state.

## Test/Build Signals
- The file lives under `interfaces/4.08`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.08` API surface reproduced here.
- As an `.mli`, it contributes API-shape checks more than standalone behavior; build failures will usually appear as signature mismatches in downstream implementation or consumer compilation.
- Streaming/stateful entry points merit behavior tests that cover exhaustion, incremental consumption, and position/state updates across repeated calls.
