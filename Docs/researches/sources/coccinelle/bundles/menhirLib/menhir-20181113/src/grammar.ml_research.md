# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/grammar.ml

## Purpose
Instantiates `GrammarFunctor.Make` on the normalized front-end grammar to produce Menhir’s main grammar/analysis module.

## Important APIs/Data Structures
- `include GrammarFunctor.Make(struct let grammar = Front.grammar let verbose = true end)`.

## Control Flow
There is no extra logic beyond functor application. Importing this module triggers the full `GrammarFunctor` implementation with the single global grammar produced by `Front`.

## Dependencies
Depends directly on `GrammarFunctor` and `Front`.

## Integration Points
This is the canonical concrete grammar module used throughout the rest of Menhir, including LR construction, back-ends, diagnostics, and interpreters.

## Risks
Because `verbose = true`, importing this module opts into diagnostics and timing/log side effects baked into `GrammarFunctor`. Multiple grammar instances are not supported here.

## Test/Build Signals
Compile-time linkage is the main signal. Any downstream module using `Grammar` indirectly validates this instantiation.
