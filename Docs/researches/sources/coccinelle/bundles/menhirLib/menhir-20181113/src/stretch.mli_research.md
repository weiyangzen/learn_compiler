# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/stretch.mli

## Purpose
This interface defines the representation of source-file fragments that Menhir preserves for semantic actions, OCaml types, and postludes.

## Important APIs/Data Structures
- `type t` stores `stretch_filename`, `stretch_linenum`, `stretch_linecount`, `stretch_raw_content`, `stretch_content`, and `stretch_keywords`.
- `type ocamltype = Declared of t | Inferred of string` distinguishes user-written type fragments from inferred textual types.

## Control Flow
- Interface-only file. The main behavioral contract is representational: a stretch keeps both raw and lexer-transformed text plus enough source metadata to re-emit line directives.

## Dependencies
- Refers to `Keyword.keyword list` and is consumed by lexer/parser/code-generation stages.
- Uses plain strings and integers for source metadata.

## Integration Points
- `Syntax` stores stretches for actions, types, and postludes.
- `Printer` consults stretch metadata to emit `#line` directives when `locate_stretches` is enabled.
- `Infer`-style phases can replace source-originated types with `Inferred of string`.

## Risks
- The distinction between `raw_content` and transformed `content` is semantically important; consumers that ignore it can misreport source locations or reproduce text incorrectly.
- Because `Inferred` drops original source provenance, later stages cannot reconstruct file/line mappings for inferred types.

## Test/Build Signals
- The comments explicitly tie this representation to lexer transformation and line-directive generation, making it a cross-module contract.
- The record shape is stable infrastructure: accidental field changes would ripple into parsing and printing code.
