# Research: sources/coccinelle/engine/flag_matcher.mli

## Purpose
This interface publishes the matcher configuration refs so other engine modules and the CLI layer can coordinate behavior without depending on implementation details.

## Important APIs/Data Structures
- Exposes ten `bool ref` values including `debug_engine`, `verbose_matcher`, `useEU`, nested-match guards, path-consistency control, and diagnostic flags.

## Control Flow
The signature itself has no flow; it defines a mutable shared state contract. Callers are expected to read or write these refs directly.

## Dependencies
The interface is standalone and type-light, which keeps it easy to import from both engine internals and option parsing code.

## Integration Points
`enter.ml` is the main writer of these refs through command-line options. Matching and control-flow construction code are the main readers.

## Risks
The lack of setters or scoped configuration means any consumer can mutate flags at any time. That simplicity is convenient but makes reproducibility depend on disciplined initialization.

## Test/Build Signals
Build health is mostly signature compatibility. Runtime validation comes from exercising CLI flags that map to these refs.
