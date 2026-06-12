# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.07/parsing.mli

## Purpose
This interface file declares parser-position queries, tracing, and low-level parser engine tables. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type parser_env`; `type parse_tables = { actions: (parser_env -> Obj.t) array ; transl_const: int array ; transl_block: int array ; lhs: string ; len: string ;...`
- Exposed exceptions: `exception Parse_error`; `exception YYexit of Obj.t`
- Representative exports: `val symbol_start : unit -> int`; `val symbol_end : unit -> int`; `val rhs_start : int -> int`; `val rhs_end : int -> int`; `val symbol_start_pos : unit -> Lexing.position`; `val symbol_end_pos : unit -> Lexing.position`; `val rhs_start_pos : int -> Lexing.position`; `val rhs_end_pos : int -> Lexing.position`

## Control Flow
- The interface exposes streaming pipelines: producers feed tokens or elements lazily, consumers advance on demand, and parser/lexer helpers maintain position or parser-engine state between steps.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.07` under `stdcompat-current`
- lexer source positions
- mutable lexer buffers
- immutable string values
- raw runtime object handles

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.07`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.
- Visible module references tie this interface to adjacent Stdlib/runtime modules: `Lexing`, `Obj`.

## Risks
- The file exposes exceptions in its API surface; consumers need explicit handling paths for failure cases rather than assuming total functions.
- Several operations are stateful or side-effecting, so ordering matters and tests should cover mutation, resource lifetimes, and interactions with shared global state.

## Test/Build Signals
- The file lives under `interfaces/4.07`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.07` API surface reproduced here.
- As an `.mli`, it contributes API-shape checks more than standalone behavior; build failures will usually appear as signature mismatches in downstream implementation or consumer compilation.
- Streaming/stateful entry points merit behavior tests that cover exhaustion, incremental consumption, and position/state updates across repeated calls.
