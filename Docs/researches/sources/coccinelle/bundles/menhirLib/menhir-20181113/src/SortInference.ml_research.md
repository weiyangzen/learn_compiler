# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/SortInference.ml

## Purpose
This module infers sorts for terminals and nonterminals in a parameterized grammar and rejects grammars whose parameter usage is ill-sorted.

## Important APIs/Data Structures
- `type sorts = GroundSort.sort StringMap.t` is the final environment returned to callers.
- `Env` maps symbol names to `SortUnification.variable` instances during constraint solving.
- `infer : grammar -> sorts` is the public driver.
- Key helpers are `check_parameter`, `enter_rule`, `check_rule`, and `check_grammar`, which impose sort-equality constraints.

## Control Flow
`infer` allocates unification variables for terminals, the pseudo-symbol `error`, and every nonterminal. It immediately ties each nonterminal to an arrow sort matching its declared formal arity, then walks the grammar. `check_parameter` distinguishes variables from total applications: variables unify with the expected sort, while applications must themselves have sort `*` and force their callee to have an arrow domain matching the actual arguments. After all declarations and rules are checked, the environment is decoded from unification variables to sort syntax and grounded so unreachable or unconstrained variables collapse to `*`.

## Dependencies
It uses `Syntax` for grammar structure, `SortUnification` for unification variables and pretty-printing, `Positions` and `Error.error` for source-located diagnostics, and `StringMap` for environments.

## Integration Points
The resulting `sorts` map is consumed directly by `SelectiveExpansion`. The pass also validates `%type`, `%on_error_reduce`, and `%attribute` declarations, so later passes can treat sort correctness as established.

## Risks
The environment keys are raw symbol names, so this pass assumes prior parsing eliminated ambiguities and anonymous rules. Several internal `assert false` cases would surface if an undeclared symbol or anonymous parameter leaked this far. Error messages depend on early arity assignment to top-level symbols, so changing allocation order would affect diagnostic quality.

## Test/Build Signals
There are explicit error paths for arity mismatches, incompatible parameterization, and cyclic sort constraints. Good tests cover: terminals forced to `*`, applications being total only, `%attribute` declarations on higher-order symbols, and unreachable grammar fragments grounding to `*` instead of leaking fresh variables.
