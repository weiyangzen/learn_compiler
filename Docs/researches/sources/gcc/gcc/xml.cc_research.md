# Research: sources/gcc/gcc/xml.cc

## Purpose

`xml.cc` implements GCC's lightweight XML tree serialization layer and the `xml::printer` builder used by XML-emitting diagnostics. It also embeds selftests for the core tree/printer behavior when checking is enabled.

## Important APIs/Data Structures

- `write_escaped_text` is the central text-escaping helper; it replaces `'`, `"`, `&`, `<`, and `>` with XML entities while streaming to a `pretty_printer`.
- `node::dump` provides a debugging path that renders any XML node subtree to a `FILE *`.
- `node_with_children` implements tree mutation helpers: `add_child`, `add_text`, `add_text_from_pp`, `add_comment`, and `find_child_element`.
- `document::write_as_xml` emits the XML declaration, optional doctype node, and all children.
- `element::write_as_xml`, `set_attr`, and `get_attr` implement tag serialization and ordered attribute storage semantics.
- `comment::write_as_xml` and `raw::write_as_xml` serialize comments and unescaped XML fragments.
- `printer` method definitions implement the stack-based builder declared in `xml-printer.h`.
- Under `CHECKING_P`, `assert_xml_print_eq` plus `xml_cc_tests` define the selftest entry points.

## Control Flow

- Serialization is recursive. `document::write_as_xml` walks top-level children, and `element::write_as_xml` walks `m_children`, increasing indentation depth for nested nodes.
- Escaping is applied only to ordinary text and attribute values through `write_escaped_text`; `raw` nodes bypass it completely.
- `node_with_children::add_text` coalesces adjacent text nodes by appending to the previous `text` child when possible instead of always adding a new node.
- `element::write_as_xml` preserves attribute insertion order by iterating `m_key_insertion_order` and then looking up current values in `m_attributes`.
- Whitespace formatting branches on `m_preserve_whitespace`: when false, child nodes are indented and newline separated; when true, child serialization is emitted without indentation newlines.
- `printer` maintains a stack of open elements. `push_tag`/`push_element` append a new child and descend, while `pop_tag` asserts stack consistency and ascends.
- Selftests build small in-memory XML trees, serialize them, and compare the resulting strings against expected literals.

## Dependencies

- Includes GCC platform headers `config.h`, `system.h`, and `coretypes.h`.
- Depends on `xml.h` and `xml-printer.h` for type declarations.
- Uses GCC's `pretty-print.h` for output accumulation and `selftest.h` / `selftest-xml.h` for unit-style checks.
- Uses standard-library containers enabled through `INCLUDE_MAP`, `INCLUDE_STRING`, and `INCLUDE_VECTOR`.

## Integration Points

- This file is the implementation side of the XML tree API exposed by `xml.h` and the builder API exposed by `xml-printer.h`.
- It is intended for structured diagnostic emission, where GCC wants XML output with stable escaping and formatting behavior.
- The selftest hook `selftest::xml_cc_tests` integrates with GCC's checking-enabled selftest harness.

## Risks

- `raw` nodes are intentionally unvalidated and can inject malformed XML or bypass escaping guarantees.
- XML comments are escaped but not structurally validated against XML comment constraints such as embedded `--`.
- Attribute ordering is tracked in both a map and a side vector, so future changes must preserve the invariant that new keys append once and updates do not duplicate ordering entries.
- `pop_tag` relies on assertions for misuse detection; in flows where checking is disabled or optional checks are turned off, stack mistakes are less visible.
- The escaping helper covers the standard five special characters but does not appear to validate the broader XML character set.

## Test/Build Signals

- The file contains explicit selftests gated by `CHECKING_P`: `test_no_dtd`, `test_printer`, `test_attribute_ordering`, and `test_comment`.
- Those tests verify XML prolog emission, nested printer behavior, attribute-order preservation, child lookup, attribute lookup, and comment serialization.
- Successful compilation also validates the intended coupling among the XML model, printer interface, pretty-printer API, and selftest headers.
