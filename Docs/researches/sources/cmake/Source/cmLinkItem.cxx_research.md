# Research: sources/cmake/Source/cmLinkItem.cxx

## Purpose
Implements the concrete behavior of `cmLinkItem`, the small value type used to represent link dependencies as either raw strings or resolved generator targets with optional feature markers.

## Important APIs/Data Structures
- Constructors support raw-string items and target-backed items.
- `AsStr()` returns the target name when `Target` is set, otherwise the stored string.
- `operator<` and `operator==` define ordering/equality for sets, maps, and comparisons.
- `ParseLinkFeature(...)` decodes `<LINK_LIBRARY:...>` and `</LINK_LIBRARY:...>` markers.

## Control Flow
The object is immutable after construction except for public fields set externally. Ordering prefers target-backed items before plain strings and uses pointer identity plus the `Cross` flag to break ties. `ParseLinkFeature` returns an optional feature name or the default feature marker for closing tags.

## Dependencies
Depends on `cmGeneratorTarget`, `cmStringAlgorithms`, and `cmLinkItem.h`.

## Integration Points
This file supports link interface/implementation graphs, link-line computation, and feature-aware parsing of generator-expression-expanded link items.

## Risks
Ordering is partly pointer-based for target items, so it is process-local rather than stable across runs. `AsStr()` hides whether an item came from a target or a raw string, which is convenient but lossy.

## Test/Build Signals
Coverage should include target vs. string ordering, `Cross` tie-breaking, stream output, and parsing of link-feature open/close markers.
