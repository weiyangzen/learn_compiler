# Research: sources/gcc/gcc/xml-printer.h

## Purpose

`xml-printer.h` declares a stack-based builder API for incrementally assembling `xml::element` trees. It sits above the raw node model from `xml.h` and gives callers a structured push/pop interface suited to diagnostic emission code.

## Important APIs/Data Structures

- `xml::printer` is the main builder. It owns no XML nodes directly; instead it holds borrowed pointers to the current stack of open elements in `m_open_tags`.
- Core mutating APIs are `push_tag`, `push_tag_with_class`, `pop_tag`, `set_attr`, `add_text`, `add_text_from_pp`, `add_raw`, `push_element`, and `append`.
- `get_insertion_point` exposes the current open element, and `get_num_open_tags` provides stack depth.
- `auto_check_tag_nesting` is an RAII guard that verifies the printer ends at the same insertion point it started with.
- `auto_print_element` is an RAII push/pop wrapper for a single element lifetime.

## Control Flow

- A caller constructs `printer` with an existing `xml::element` that acts as the insertion root.
- `push_tag` and `push_tag_with_class` conceptually descend into a new child element by appending a child and pushing that child onto `m_open_tags`.
- `pop_tag` moves back up the tree by removing the current top element from the stack, optionally asserting that the expected tag name matches.
- Text, raw XML, attributes, and arbitrary nodes are always applied to the current top-of-stack insertion point.
- The RAII helpers enforce structured lifetimes around this manual stack discipline, especially in code paths with early exits or nested helper calls.

## Dependencies

- Depends on the XML node model from `xml.h`, especially `xml::element` and `xml::node`.
- Uses C++ standard-library types such as `std::string`, `std::vector`, and `std::unique_ptr`.
- `add_text_from_pp` and `dump` expose coupling to GCC's `pretty_printer`.
- Runtime validation relies on `gcc_assert`.

## Integration Points

- This header is the ergonomic XML-construction layer for code that wants to emit structured diagnostics without manipulating child vectors directly.
- It depends on `xml.cc` for method definitions and therefore shares behavior with the serializer and XML selftests there.
- `push_tag_with_class` shows a specific integration pattern with diagnostic styling or classification code that wants an HTML/XML-style `class` attribute convention.

## Risks

- `m_open_tags` stores borrowed pointers into the tree; misuse would be dangerous if callers appended nodes not anchored in the same ownership graph.
- Correctness depends on balanced push/pop behavior. If callers bypass the RAII helpers, mismatched nesting can survive until an assertion fires.
- `add_raw` intentionally bypasses escaping and structural checks, so it can inject malformed or unsafe XML fragments.
- The tag-name validation in `pop_tag` is optional through `check_popped_tags`, which is useful for some flows but reduces protection against stack misuse.

## Test/Build Signals

- This file is declarations only, so build confidence comes from successful compilation against `xml.cc`.
- Behavioral signals come indirectly from the `xml.cc` selftests, which exercise printer nesting, attribute insertion, and serialized output shape.
