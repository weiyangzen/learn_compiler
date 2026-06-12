# Research: sources/coccinelle/ctl/ctl_engine.mli

## Purpose
Declares the public interface of the generic CTL engine and the graph/predicate/substitution module contracts needed to instantiate it.

## Important APIs/Data Structures
Exports module types `SUBST`, `GRAPH`, `PREDICATE`, the `OGRAPHEXT_GRAPH` adapter, the `CTL_ENGINE` functor with `sat` and `print_bench`, and trace-query helpers.

## Control Flow
No runtime logic lives here; the interface constrains how engine instantiation and CTL evaluation are exposed to clients.

## Dependencies
Depends on `Ast_ctl` types and on `ctl_engine.ml` satisfying the signature.

## Integration Points
This is the stable API surface consumed by wrappers, tests, and any external client that wants CTL evaluation without reaching into implementation details.

## Risks
Interface changes ripple widely because the functor boundary is central to the subsystem.

## Test/Build Signals
OCaml interface checking and downstream functor instantiation are the key signals.
