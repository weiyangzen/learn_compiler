# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/pprint.mli

## Purpose
This interface publishes the full document algebra and rendering toolkit used by Menhir for pretty-printing and source-style value rendering.

## Important APIs/Data Structures
- Abstract `document` plus constructors for concatenation, grouping, indentation, line-breaking, punctuation, containers, and sequencing.
- `RENDERER` exposes `pretty` and `compact`.
- `Channel` and `Buffer` provide concrete renderer instances.
- `VALUE_REPRESENTATION` and `DOCUMENT_VALUE_REPRESENTATION` define an extensible interface for rendering arbitrary values; `ML` implements it for OCaml-like output.

## Control Flow
- Interface-only file; its main behavioral contract is that documents are built compositionally and rendered later by a renderer implementation.
- Grouping/flattening semantics are expressed through combinator documentation, especially `break`, `surround*`, `seq*`, and operator aliases.

## Dependencies
- Depends on standard channel and buffer types.
- Serves as shared infrastructure for code generators, printers, and potentially debugging output across the Menhir codebase.

## Integration Points
- Clients can remain abstract over render target by depending only on `document` constructors and `RENDERER`.
- The exposed punctuation/combinator set encourages consistent formatting patterns across generated code.
- The value-representation signatures allow other modules to plug in custom printers while reusing Menhir’s layout engine.

## Risks
- The interface is large; seemingly minor semantic changes to flattening or grouping would have wide downstream impact.
- Several documented layout contracts rely on consumers understanding “flat” versus broken rendering modes.

## Test/Build Signals
- Extensive API comments act as the primary specification for renderer behavior.
- The presence of deprecated aliases (`line`, `softline`, etc.) signals long-lived compatibility concerns.
