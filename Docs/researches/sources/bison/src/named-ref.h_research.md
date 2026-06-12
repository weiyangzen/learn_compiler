# Research: sources/bison/src/named-ref.h

## Purpose
This header declares the lightweight data model for named references attached to rule symbols. It gives the reader/parser layers a common type for carrying user-written symbolic names plus source locations.

## Important APIs/Data Structures
`named_ref` contains `uniqstr id` and `location loc`. The API surface is minimal: `named_ref_new`, `named_ref_copy`, and `named_ref_free`.

## Control Flow
There is no executable logic here. The header simply defines the ownership and data-shape contract used by the implementation and its consumers.

## Dependencies
It depends on `location.h` and `uniqstr.h` because the structure stores both source location and an interned identifier.

## Integration Points
Any grammar parsing code that needs to remember symbolic references in rule actions can include this header and store `named_ref` instances. Because the type embeds `location`, it naturally integrates with the diagnostic stack.

## Risks
The type is intentionally shallow; callers must understand that `uniqstr` identity and lifecycle are external. If consumers expect deep ownership semantics, they could free or mutate the wrong storage.

## Test/Build Signals
`local.mk` lists this header in the main source set. Indirect validation comes from successful parsing and reporting of named references in grammars that use them.
