# Research: sources/cmake/Source/cmStandardLevelResolver.h
## Purpose
Declares the service object responsible for resolving requested compile features and language standard levels against a `cmMakefile`.

## Important APIs/Data Structures
The public surface includes `GetCompileOptionDef`, `GetEffectiveStandard`, `GetLevelString`, feature classification methods, and helpers to determine required standards or standard availability. The only stored state is a raw `cmMakefile*`.

## Control Flow
The resolver is a thin facade: callers provide a target, language, config, or feature string, and the implementation computes flags, standard strings, or errors from the makefile's compiler metadata and policy state.

## Dependencies
Relies on forward-declared `cmMakefile`, `cmGeneratorTarget`, `cmTarget`, `cmStandardLevel`, `cmValue`, and `cm::optional`.

## Integration Points
This header is consumed by target configuration and generation code that needs standard-selection decisions without duplicating compiler feature logic.

## Risks
The interface is stringly typed and mixes return values with optional error output parameters. Because the resolver only owns a raw `cmMakefile*`, its lifetime assumptions are external.

## Test/Build Signals
Compile-time signals are mainly interface consistency with target and makefile classes. Real behavioral coverage must come from configure-time tests that exercise multiple languages, policies, and compiler tables.
