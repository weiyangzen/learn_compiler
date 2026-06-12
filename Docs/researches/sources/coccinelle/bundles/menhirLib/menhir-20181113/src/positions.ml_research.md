# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/positions.ml

## Purpose
This module extends `Lexing.position` handling with a paired-range type plus helpers for attaching source locations to arbitrary values.

## Important APIs/Data Structures
- `type t = position * position` stores start/end positions.
- `type 'a located = { value; position }` is the standard decorated payload used across syntax structures.
- Key constructors and accessors: `with_pos`, `with_loc`, `with_cpos`, `unknown_pos`, `value`, `position`, `decompose`.
- Range helpers: `join`, `joinf`, `ljoinf`, `join_located`, `join_located_list`, `start_of_position`, `end_of_position`.
- Formatting helpers: `string_of_lex_pos`, `string_of_pos`, `string_of_cpos`.

## Control Flow
- Most functions are direct projections or record rebuilds that preserve location data while mapping payloads.
- `join` handles `dummy` specially so unknown endpoints can be merged without erasing known positions.
- `join_located_list` first maps out values, then folds positions with `ljoinf`.
- `cpos` and `with_cpos` read the lexer’s current token bounds from a `Lexing.lexbuf`.

## Dependencies
- Opens `Lexing`.
- Uses `Printf` for position rendering.
- Serves as a foundational utility for parser- and grammar-level modules.

## Integration Points
- Higher-level syntax modules can consistently attach and combine source spans using `'a located`.
- Error and warning pipelines consume `positions = t list`, with `one` and `lexbuf` bridging single locations and lexer state.
- The formatting helpers support editor-friendly diagnostic strings.

## Risks
- `characters` assumes both positions are on the same line and intentionally reuses `p1.pos_bol`; multi-line spans are summarized only by endpoints.
- `dummy` is a sentinel; incorrect propagation can hide missing source information.
- `join_located_list` trusts the provided value transformation to preserve list shape expectations.

## Test/Build Signals
- The code contains explicit comments about temporary API complexity and diagnostic use.
- Implementation is small and deterministic, with no external mutable state beyond lexer inputs.
- Debug helper `print` suggests low-level inspection support during parser development.
