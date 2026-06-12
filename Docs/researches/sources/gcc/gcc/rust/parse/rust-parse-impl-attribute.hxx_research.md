# Research: sources/gcc/gcc/rust/parse/rust-parse-impl-attribute.hxx

## Purpose
`rust-parse-impl-attribute.hxx` implements attribute parsing for the templated Rust parser, covering doc comments, inner attributes, outer attributes, attribute bodies, and contiguous attribute blocks.

## Important APIs/Data Structures
- Key parser members are `parse_doc_comment`, `parse_inner_attribute`, `parse_outer_attribute`, `parse_attribute_body`, `parse_inner_attributes`, and `parse_outer_attributes`.
- It constructs `Parse::AttributeBody`, `AST::Attribute`, `AST::SimplePath`, `AST::SimplePathSegment`, `AST::AttrInputLiteral`, and `AST::LiteralExpr`.
- It returns `tl::expected<AST::Attribute, Parse::Error::Attribute>` and `tl::expected<Parse::AttributeBody, Parse::Error::AttributeBody>` for precise error handling.
- It relies on token IDs such as `INNER_DOC_COMMENT`, `OUTER_DOC_COMMENT`, `HASH`, `EXCLAM`, `LEFT_SQUARE`, and `RIGHT_SQUARE`.

## Control Flow
- `parse_doc_comment` rewrites a doc-comment token into an attribute body equivalent to `doc = "..."`
  using a one-segment path and a string literal attr input.
- `parse_inner_attribute` first special-cases inner doc comments, then parses `#![ ... ]`, emitting an error if `!` is missing after `#`.
- `parse_outer_attribute` handles outer doc comments, explicitly rejects misplaced inner doc comments with error `E0753`, and parses `#[ ... ]`.
- `parse_attribute_body` parses a required simple path, then optional attribute input. A missing attr input is accepted as `nullptr`, while invalid paths or malformed inputs are reported through `Parse::Error::AttributeBody`.
- `parse_inner_attributes` and `parse_outer_attributes` loop over contiguous prefixes only, collecting successfully parsed attributes until the prefix no longer matches or a malformed attribute halts the run.

## Dependencies
- Includes `rust-parse.h`, `rust-parse-error.h`, `rust-attribute-values.h`, and `expected.h`.
- Depends on AST attribute/path/input node types and parser helpers such as `parse_simple_path`, `parse_attr_input`, `skip_after_end_attribute`, `skip_token`, and `add_error`.
- Uses attribute-name constants from `Values::Attributes::DOC`.

## Integration Points
- This file is the parser entry point for all attribute-bearing syntax in expressions, items, and block contents.
- Doc comments are normalized into ordinary attributes here, so later passes can treat both forms uniformly.
- Expression parsing in `rust-parse-impl-expr.hxx` reuses `parse_outer_attributes` when an expression starts with `#`.

## Risks
- The contiguous-block parsers stop on the first malformed attribute, so a single bad attribute can suppress later valid ones in the same run.
- `parse_attribute_body` silently accepts a missing attr input but treats other attr-input problems as hard failure; callers must understand that distinction.
- Several recovery comments still say "skip after somewhere?" or rely on `skip_after_end_attribute`, indicating incomplete or localized recovery strategy.

## Test/Build Signals
- No dedicated tests are embedded here.
- Build success depends on parser helpers declared in the main parser header and on AST attribute constructors staying stable.
- Good regression coverage would include doc comments, mixed inner/outer attribute blocks, malformed `#!` vs `#[` forms, and empty attribute paths.
