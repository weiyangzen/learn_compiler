# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/tools/interface_dumper.mli

## Purpose
This file is the declared interface for `interface_dumper`, but it is intentionally empty. That means the corresponding implementation is built as a command-line tool without any public library surface that other OCaml modules in the package are meant to consume directly.

## Important APIs/data structures
There are no exported values, types, modules, or exceptions. The substantive contract is therefore negative: outside code should treat `interface_dumper.ml` as an executable implementation detail rather than a reusable module API.

## Control flow
No control flow is expressed here. Any meaningful execution path lives exclusively in `interface_dumper.ml`, whose `main` function is invoked when the tool runs as a program.

## Dependencies
The empty interface keeps compile-time dependencies low because no signature has to be maintained for consumers. Build dependencies still exist indirectly through the implementation and the `tools/Makefile`, but they are not surfaced here.

## Integration points
Its main integration role is with the OCaml compilation model: providing an empty `.mli` constrains what the implementation may expose while signaling that no external module should rely on internal helper functions. The actual external integration point is the executable built from the implementation file.

## Risks
The risk is mostly maintainability: an empty interface provides no guidance to future maintainers about intended reuse boundaries beyond 'do not depend on this as a library'. If helper reuse becomes desirable later, the lack of an explicit signature can delay design pressure until after implementation details have spread.

## Test/build signals
The build signal is simple: the empty interface must still compile cleanly alongside `interface_dumper.ml` and allow the tool binary to link. Its emptiness also indicates that validation should focus on executable behavior rather than module-level API conformance.
