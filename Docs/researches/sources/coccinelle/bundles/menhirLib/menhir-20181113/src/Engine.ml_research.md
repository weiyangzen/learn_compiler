# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Engine.ml

## Purpose
Implements Menhir's table-driven LR runtime. The `Make(T : TABLE)` functor turns parser tables and semantic actions into both monolithic and incremental parser engines.

## Important APIs/data structures
`'a env` aliases `EngineTypes.env` and carries the lookahead triple, stack, current state, and error flag. `'a checkpoint` models parser suspension and termination via `InputNeeded`, `Shifting`, `AboutToReduce`, `HandlingError`, `Accepted`, and `Rejected`.

## Control flow
`start` builds the sentinel stack and initial environment, then enters `run`. `run` either requests input or moves into `check_for_default_reduction`. Normal execution flows through `discard`, `T.action`, `shift`, `announce_reduce`, `reduce`, and `accept`. Error handling flips `env.error`, then loops through `error`, `error_shift`, `error_reduce`, and `error_fail` until recovery or `Rejected`. The monolithic `loop` repeatedly calls `offer` and `resume`. Helper paths expose stack inspection, `acceptable`, `force_reduction`, `pop`, and `input_needed`.

## Dependencies
Uses `EngineTypes` for parser table contracts and stack/env shapes, `General` for lazy stack streams, and `Lexing.position` throughout. It depends on table-supplied callbacks such as `default_reduction`, `action`, `goto_prod`, `semantic_action`, `may_reduce`, and logging hooks.

## Integration points
This is the central runtime consumed by generated table parsers and by `InspectionTableInterpreter.feed`-based recovery tooling. `IncrementalEngine.ml` documents the public shape of the interface that this implementation satisfies.

## Risks
The implementation uses `Obj.magic` for dummy tokens and polymorphic checkpoint exposure, so type safety relies on generator invariants. Semantic actions may raise `Error` or perform side effects; helper APIs like `acceptable`, `shifts`, and `force_reduction` can replay them. `input_needed` can manufacture unusual state/lookahead combinations during custom recovery.

## Test/build signals
No file-local tests appear here. Build relevance comes from `Makefile` stage targets that compile Menhir and MenhirLib; this file is core runtime code, so breakage should surface quickly in stage1/stage2 builds and in any table backend parser execution.
