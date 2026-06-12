# Research: sources/coccinelle/ctl/ast_ctl.ml

## Purpose
Defines the core CTL abstract syntax for Coccinelle, including temporal operators, quantification, substitutions, witness trees, traversal direction, and modification annotations.

## Important APIs/Data Structures
Key types are `generic_ctl`, `direction`, `generic_subst`, `generic_substitution`, `generic_witnesstree`, and `modif`. Helper functions `unwrap`, `rewrap`, and `get_line` preserve formula-plus-metadata packaging.

## Control Flow
The module is almost entirely type declarations and tiny helpers. It does not evaluate CTL; it establishes the shared data contract that parsing, printing, and model checking all consume.

## Dependencies
Self-contained apart from the OCaml language runtime. The dependency direction points outward: most other `ctl` modules depend on these types.

## Integration Points
Acts as the central schema for the whole CTL subsystem, so changes here propagate to printers, wrappers, engines, and tests.

## Risks
Variant-constructor changes are high-risk because they can silently alter semantics or trigger widespread non-exhaustive pattern updates downstream.

## Test/Build Signals
Type-checking and interface compatibility across the rest of `ctl` are the main signals that this contract remains coherent.
