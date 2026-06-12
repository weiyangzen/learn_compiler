# Research: sources/cmake/Source/cmFileSet.h

## Purpose
`cmFileSet` declares the target-attached data model for CMake file sets: named collections of directories/files plus structured properties that affect compilation and installation semantics.

## Important APIs/Data Structures
- Construction requires `cmMakefile*`, `cmTarget*`, file-set `name`, `type`, and `Visibility`.
- Accessors expose identity (`GetName`, `GetType`, `GetVisibility`) and convenience predicates (`IsForSelf`, `IsForInterface`, `CanBeIncluded`).
- The class stores directory and file entries as `std::vector<BT<std::string>>`, preserving origin backtraces.
- Structured property vectors exist for include directories, interface include directories, compile options, interface compile options, compile definitions, and interface compile definitions.
- Generic property storage falls back to `cmPropertyMap`.

## Control Flow
The header lays out a mutable container API: clear/add entries, then set/append/query properties. It also distinguishes self-only versus interface-visible data, which drives the implementation's property gating.

## Dependencies
It depends on `cmFileSetMetadata` for visibility and special type constants, `cmListFileCache` for backtrace-aware strings, `cmPropertyMap` for generic property storage, and forward declarations of `cmMakefile`/`cmTarget`.

## Integration Points
This class sits between target-level build metadata and file-set-specific consumers. The implementation will consult the owning makefile for backtraces and the owning target for imported/non-imported policy decisions.

## Risks
The mix of structured fields and generic properties increases the chance of inconsistencies if new property names are added without corresponding structured handling. `CanBeIncluded` hard-codes `CXX_MODULES` as a non-includable special case, so future type additions need parallel review.

## Test/Build Signals
Tests should validate the public API surface rather than only internal vectors: visibility predicates, entry accumulation, structured property access, and generic property fallthrough. Header build risk is moderate because it pulls several commonly used project types into one surface.
