# Research: sources/cmake/Source/cmLinkItemGraphVisitor.cxx

## Purpose
Implements graph traversal over `cmLinkItem` dependencies, visiting each item once and reporting direct and indirect dependency edges to subclasses.

## Important APIs/Data Structures
- `VisitItem(...)` is the public traversal entry point.
- Overloaded `VisitLinks(...)` expands one item across all generator configurations and one specific configuration.
- `VisitedItems` and `VisitedLinks` deduplicate traversal work.
- `GetDependencies(...)` builds a sorted `DependencyMap` from implementation libraries, interface libraries, object libraries, and utility items.

## Control Flow
Traversal first checks whether an item string has already been visited globally. For target-backed items, it iterates all generator configs, collects dependencies for each config, recursively visits dependees, emits `OnDirectLink`, optionally emits `OnIndirectLink` when the current node is not the root item, and then recursively explores three contexts: dependee as its own root, dependee under the current item, and dependee under the original root. Link deduplication prevents repeated direct-edge notifications.

## Dependencies
Depends on `cmGeneratorTarget`, `cmMakefile`, `cmListFileCache`, and `cmLinkItem`.

## Integration Points
This file provides reusable traversal for analyses that need dependency graphs without reimplementing cycle handling and configuration expansion.

## Risks
Visited-item deduplication is keyed only by `AsStr()`, so different target contexts that stringify the same way collapse together. The triple-recursion pattern is subtle and can be hard to reason about without strong tests.

## Test/Build Signals
Tests should cover cycles, public-vs-interface edge promotion, object/utility dependencies, multi-config traversal, and indirect-link callbacks.
