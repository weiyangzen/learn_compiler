# Research: sources/cmake/Source/cmLinkItemGraphVisitor.h

## Purpose
Declares an abstract visitor for traversing a target/link-item dependency graph while centralizing cycle handling and visitation order.

## Important APIs/Data Structures
- Public `VisitItem(cmLinkItem const&)` starts traversal.
- Pure virtual hooks `VisitGraph`, `OnItem`, `OnDirectLink`, and `OnIndirectLink` define subclass extension points.
- `DependencyType` distinguishes link-interface, public, private, object, and utility relationships.
- Private state stores visited item names and visited depender/dependee pairs.

## Control Flow
Subclasses provide output logic only; this base class controls recursion, deduplication, and dependency extraction.

## Dependencies
Depends on `cmLinkItem.h`, `<map>`, `<set>`, `<string>`, and forward-declares `cmGeneratorTarget`.

## Integration Points
It is a reusable graph-analysis abstraction for the link subsystem.

## Risks
The visitor API exposes only strings and `cmLinkItem`s, so subclasses that need richer configuration context must infer it externally.

## Test/Build Signals
Coverage should verify that subclass hooks fire in the expected order and that duplicate/cyclic edges are suppressed.
