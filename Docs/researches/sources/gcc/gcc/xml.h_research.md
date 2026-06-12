# Research: sources/gcc/gcc/xml.h

## Purpose

`xml.h` declares GCC's in-memory XML tree representation. It provides a minimal polymorphic node hierarchy for building documents, elements, text nodes, comments, raw fragments, and optional doctype nodes before serialization.

## Important APIs/Data Structures

- `xml::node` is the abstract base class. It defines `write_as_xml`, debug dumping, and lightweight RTTI hooks `dyn_cast_text` and `dyn_cast_element`.
- `xml::text` stores escaped character data in `m_str`.
- `xml::node_with_children` is the shared base for tree containers and exposes `add_child`, `add_text`, `add_text_from_pp`, `add_comment`, and `find_child_element`.
- `xml::document` adds top-level document behavior and owns an optional `m_doctypedecl`.
- `xml::doctypedecl` is an abstract placeholder node type for doctype implementations.
- `xml::element` models a tag with `m_kind`, `m_preserve_whitespace`, `m_attributes`, and `m_key_insertion_order`, plus `set_attr` and `get_attr`.
- `xml::comment` and `xml::raw` represent comments and direct XML source injection respectively.

## Control Flow

- Users construct a node tree rooted in either `document` or `element`, then invoke `write_as_xml` polymorphically on the root.
- Container mutation funnels through `node_with_children`, which owns child nodes via `std::unique_ptr`.
- Type-sensitive code is expected to use the narrow `dyn_cast_*` hooks rather than C++ RTTI.
- `element` tracks attribute insertion order separately from attribute storage so serialization can preserve original insertion chronology instead of map sort order.

## Dependencies

- Requires GCC's `pretty_printer` interface for serialization signatures.
- Uses `FILE *` for debug dumping.
- Depends on C++ library facilities including `std::string`, `std::vector`, `std::map`, and `std::unique_ptr`.
- The implementation of all nontrivial methods lives in `xml.cc`.

## Integration Points

- `xml-printer.h` builds directly on this model by treating `xml::element` as an insertion point and by appending `xml::node` subclasses.
- Diagnostic or reporting code can use the hierarchy directly when it needs precise control beyond the printer abstraction.
- The abstract `doctypedecl` slot gives downstream code a place to introduce DTD emission without changing `document` ownership structure.

## Risks

- `raw` intentionally bypasses escaping, so callers can compromise well-formedness if they inject arbitrary strings.
- Attribute ordering depends on maintaining both `m_attributes` and `m_key_insertion_order`; incorrect updates could serialize stale or duplicated ordering information.
- `doctypedecl` is abstract in this header, so any extension must ensure a concrete subclass obeys the serializer contract.
- The custom `dyn_cast_*` hooks only expose text and element downcasts; adding more specialized node handling may tempt ad hoc type checks elsewhere.

## Test/Build Signals

- This file is declaration-only; its direct build signal is that `xml.cc` compiles and links against it.
- Behavioral coverage comes from the selftests implemented in `xml.cc`, which exercise document serialization, element nesting, attribute lookup/order, and comments.
