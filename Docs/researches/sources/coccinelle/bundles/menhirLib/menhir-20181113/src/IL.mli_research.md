# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/IL.mli

## Purpose
Defines Menhir's internal intermediate language for generating OCaml interfaces and implementations.

## Important APIs/data structures
The file is a large mutually recursive AST. Interface-side nodes include `interface`, `interface_item`, `module_type`, `excdef`, `typedef`, `typ`, and `typescheme`. Structure-side nodes include `expr`, `pattern`, `branch`, `modexpr`, `program`, `structure`, and `structure_item`. Nodes cover functions, matches, exceptions, records, arrays, textual OCaml fragments, and module constructs.

## Control flow
There is no runtime behavior here; the "control flow" is structural. Producers build this AST, and pretty-printers or code generators walk it recursively.

## Dependencies
Refers to `Stretch.t` and `Stretch.ocamltype` for embedded textual OCaml fragments. Otherwise it is self-describing.

## Integration points
This signature is the core contract for code-generation passes. Printers, transformations, and dead-code/inlining phases elsewhere in Menhir all need to agree on these constructors.

## Risks
The AST is broad and mostly unvalidated by types beyond constructor shape. Invariants such as tuple normalization or meaning of `EMagic`/`ERepr` are conventional. Any constructor change can ripple across many code-generation passes.

## Test/build signals
Compilation of producers and consumers is the main signal. Pretty-printer or generated-code regressions are likely if this AST drifts semantically.
