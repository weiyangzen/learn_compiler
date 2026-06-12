# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/codeBits.ml

## Purpose
This helper module provides small IL-construction utilities used throughout the code and table backends.

## Important APIs/Data Structures
- Tuple constructors: `etuple`, `ptuple`.
- Conditional list builders: `listif`, `elementif`, `listiflazy`.
- Standard type constructors: `tunit`, `tbool`, `tint`, `tstring`, `texn`, `tposition`, `tlocation`, `tlexbuf`, `tobj`, `tvar`, `scheme`, `type2scheme`.
- Let-building helpers: `blet`, `mlet`, `eletand`.
- Constants/builders: `eraisenotfound`, `bottom`, `etrue`, `efalse`, `eboolconst`, `enone`, `esome`, `elist`, `pint`, `arrow`, `arrowif`, `marrow`.
- Namespacing helpers: `prefix`, `dataprefix`, `tvprefix`, `interface_to_structure`, `with_types`, `mapp`.

## Control Flow
Most functions are pure constructors with local simplification. `blet` and `eletand` remove useless bindings such as `let x = x` and collapse trivial cases to keep generated IL smaller. `interface_to_structure` filters interface items so only exception and type definitions survive into structures, and `mapp` builds nested functor applications.

## Dependencies
It depends on `IL` only, plus standard list operations.

## Integration Points
`action.ml`, `codePieces.ml`, and `codeBackend.ml` use these utilities extensively to build readable and compact IL rather than constructing raw nodes directly.

## Risks
These helpers affect generated code shape globally. A bug in simplification, especially around `eletand`, could introduce variable-capture or evaluation-order changes across every backend.

## Test/Build Signals
Unit tests should cover let simplification edge cases, tuple singleton/empty normalization, generated function-type associativity through `marrow`, and preservation of definitions when converting interfaces to structures.
