# Research: sources/coccinelle/ocaml/exposed_modules.mli

## Purpose
This interface defines the scripting-visible module set by re-exporting exact module types for selected internal Coccinelle modules. It constrains what the implementation in `exposed_modules.ml` must provide.

## Important APIs/data structures
Each exposed module is declared as `module type of struct include ... end`, which preserves the current public signature of the underlying module without hand-copying it. The exposed set matches parser modules, global utilities, SmPL AST modules, and `Dumper`.

## Control flow
This file has no runtime behavior. Its role is to pin the compile-time contract for the bundle of exposed modules.

## Dependencies
The interface depends directly on the named modules it includes. That means changes in any of those module signatures can propagate here automatically and then outward into script-compilation surfaces.

## Integration points
This `.mli` pairs with `exposed_modules.ml` and feeds into the larger `coccilib` surface. It is part of the chain that lets generated OCaml code type-check against Coccinelle internals without importing each implementation directly.

## Risks
Using `module type of` keeps the interface current, but it also makes the exposure set highly sensitive to upstream signature changes. That can unintentionally expand or shrink the script-visible API when internal modules evolve.

## Test/build signals
Successful signature checking between `exposed_modules.mli` and `exposed_modules.ml` is the immediate build signal. Downstream failures would show up when compiling `coccilib` or OCaml semantic-patch code that relies on these modules.
