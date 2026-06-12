# Research: sources/cmake/Source/cmXMLWriter.cxx

## Purpose
Implements a structured XML writer with indentation, attribute formatting, content escaping support, and simple RAII companion types.

## Important APIs/Data Structures
- Document methods: `StartDocument` and `EndDocument`.
- Element methods: `StartElement`, `EndElement`, `Element`, `BreakAttributes`, `Comment`, `CData`, `Doctype`, `ProcessingInstruction`, and `FragmentFile`.
- Internal state tracks the open-element stack, indentation element, nesting depth, and whether content or broken attributes are active.

## Control Flow
The writer maintains a stack of open element names. `StartElement` closes any prior open start tag, emits indentation/newlines as needed, pushes the new name, and marks the tag as open. `Attribute` calls route through `PreAttribute`, while content routes through `PreContent`; both ensure the start tag is closed at the right time.

`EndElement` emits either `/>` for still-open empty elements or a full closing tag after optional indentation. Helper methods centralize line-break decisions, indentation, and delayed start-tag closure.

## Dependencies
- `cmsys/FStream.hxx` for fragment-file inclusion.
- `cmXMLSafe` through the header templates.
- Assertions for internal consistency.

## Integration Points
This writer is the XML emission primitive used by Xcode scheme generation and likely other XML-producing parts of CMake. `FragmentFile` also allows inclusion of prebuilt XML snippets from disk.

## Risks
The API is stateful and requires properly nested calls; misuse trips assertions rather than recoverable errors. `FragmentFile` blindly streams file contents, so callers must ensure the fragment is valid in context. Formatting decisions depend on `IsContent`, which means mixed-content XML could be awkward if callers alternate text and nested elements unexpectedly.

## Test/Build Signals
Tests should cover empty elements, nested elements, broken-attribute formatting, content escaping, comments/CDATA/doctype emission, fragment inclusion, and assertion behavior for mismatched nesting in debug builds.
