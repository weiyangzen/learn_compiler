# Research: sources/coccinelle/ctl/wrapper_ctl.mli

## Purpose
Publishes the wrapped-CTL types and wrapper-engine API used to combine generic CTL evaluation with predicate modification metadata.

## Important APIs/Data Structures
Exports `wrapped_ctl`, `wrapped_binding`, `labelfunc`, `preprocfunc`, and the `CTL_ENGINE_BIS` functor with nested wrapper environment, predicate, engine, and `satbis` entry points.

## Control Flow
No executable logic; this file fixes the contracts that wrapper clients compile against.

## Dependencies
Depends on `Ast_ctl`, `Ctl_engine`, and the implementation module `wrapper_ctl.ml`.

## Integration Points
Defines the public seam for consumers that need cleaned wrapped-engine results instead of the raw generic engine interface.

## Risks
The signature is dense and generic, so even small type changes can cascade through many callers.

## Test/Build Signals
Downstream functor instantiation success is the primary signal.
