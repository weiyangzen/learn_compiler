# Research: sources/gcc/gcc/rust/util/rust-unwrap-segment.cc

## Purpose
This file provides concrete overloads for extracting common metadata from different Rust AST path-segment types. It complements the template-heavy header by defining the per-segment `NodeId` and lang-item access policy in one place.

## Important APIs/data structures
- `unwrap_segment_node_id(const AST::TypePathSegment&)`
- `unwrap_segment_node_id(const AST::SimplePathSegment&)`
- `unwrap_segment_node_id(const AST::PathExprSegment&)`
- `unwrap_segment_get_lang_item(const AST::TypePathSegment&)`
- `unwrap_segment_get_lang_item(const AST::SimplePathSegment&)`
- `unwrap_segment_get_lang_item(const AST::PathExprSegment&)`
- All functions operate on AST node types declared in `ast/rust-path.h` and return either `NodeId` or `tl::optional<LangItem::Kind>`.

## Control flow
- Each `unwrap_segment_node_id` overload is a trivial forwarder to `seg.get_node_id()`.
- `unwrap_segment_get_lang_item` has one meaningful branch: for `AST::TypePathSegment`, it checks `seg.is_lang_item()` and returns either `seg.get_lang_item()` or `tl::nullopt`.
- The `SimplePathSegment` and `PathExprSegment` lang-item overloads always return `tl::nullopt`, codifying that these segment kinds do not carry lang-item state in this abstraction.

## Dependencies
- Includes `ast/rust-path.h`.
- Uses `NodeId`, `LangItem::Kind`, and `tl::optional` types established by headers included from `rust-unwrap-segment.h`.

## Integration points
- Serves the declarations in `rust-unwrap-segment.h`.
- Lets generic path-handling code ask for node IDs or lang-item annotations without hard-coding AST subtype switches.
- Supports diagnostics, type inference, or resolution code that needs a uniform path-segment accessor layer.

## Risks
- The policy is intentionally asymmetric: only `TypePathSegment` participates in lang-item extraction. If other segment classes gain lang-item semantics later, this file becomes a silent mismatch point.
- The implementation is thin and depends on AST accessor stability; any rename or contract change in the AST classes breaks it immediately.

## Test/build signals
- There are no file-local tests.
- The primary build signal is successful linkage against the overload declarations from `rust-unwrap-segment.h` and the AST accessor methods from `ast/rust-path.h`.
