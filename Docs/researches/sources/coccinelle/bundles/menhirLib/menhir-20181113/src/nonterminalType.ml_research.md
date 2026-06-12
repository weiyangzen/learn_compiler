# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/nonterminalType.ml

## Purpose
`nonterminalType.ml` builds the inspection-mode GADT that reifies nonterminal symbols at the type level for generated interfaces.

## Important APIs/data structures
It defines naming helpers `tcnonterminalgadt`, `tnonterminalgadt`, and `tnonterminalgadtdata`, plus `nonterminalgadtdef` that returns an `IL.interface`. It uses `MissingOCamlType` internally to distinguish missing type information while assembling the GADT.

## Control flow
`nonterminalgadtdef` asserts inspection mode, then iterates over grammar nonterminals in internal order, asking `ocamltype_of_symbol` for each type. If all types are known, it emits a sum-type declaration whose constructors carry type indices only. If a type is missing, behavior depends on `Settings.infer`: in depend modes it emits an empty mock definition; in normal non-infer mode it reports a user-facing error; other inference states are treated as impossible.

## Dependencies
It depends on `UnparameterizedSyntax`, `IL`, `Settings`, `Error`, `Misc.normalize`, and grammar type lookup helpers.

## Integration points
Code generators use the produced `IL.interface` in inspection mode. The file is also entangled with dependency-generation workflows where mock `.mli` files are needed before type inference has completed.

## Risks
The fallback-to-mock behavior is intentionally mode-sensitive, so build semantics differ depending on dependency/inference mode. Constructor ordering matters and is documented as important for unsafe integer conversions in inspection tables.

## Test/build signals
Inspection-mode builds, depend-mode mock interfaces, and errors on missing `%type` information are the key validation signals. The comments explicitly highlight these scenarios.
