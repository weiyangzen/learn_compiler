# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/unparameterizedPrinter.mli

## Purpose
Declares the public pretty-printing API for unparameterized grammars and documents the behavior changes induced by the different print modes.

## Important APIs/Data Structures
- Single exported function: `print : Settings.print_mode -> out_channel -> UnparameterizedSyntax.grammar -> unit`.
- The comments describe unit-action and unit-token behavior as part of the contract.

## Control Flow
The interface intentionally compresses the module into one entrypoint: callers choose a mode and stream destination, then the implementation handles all grammar traversal and formatting decisions.

## Dependencies
Depends on `Settings.print_mode` and `UnparameterizedSyntax.grammar` types.

## Integration Points
Acts as the boundary between grammar-processing passes and any component that needs textual grammar output. Downstream code does not need to know about the internal functorized printer.

## Risks
Most semantic caveats are hidden in the implementation, so users must rely on the comments to understand destructive transformations such as action removal or token type erasure.

## Test/Build Signals
The primary signal is signature conformance with `unparameterizedPrinter.ml`. Consumer code compiling against this entrypoint validates the interface shape.
