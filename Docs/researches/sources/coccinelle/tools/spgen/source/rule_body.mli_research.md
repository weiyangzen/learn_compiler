# Research: sources/coccinelle/tools/spgen/source/rule_body.mli

## Purpose
Specifies the API for generating and printing the body portion of a context rule.

## Important APIs/Data Structures
- Abstract `type t`
- `generate ~context_mode ~disj_map ~minus_rule`
- `print`

## Control Flow
The interface documents the two major outputs: the names of added metapositions and the generated body plus optional disjunction body.

## Dependencies
Uses `Detect_patch.t` and `Ast0_cocci.rule`.

## Integration Points
Consumed by `context_rule.ml`, which pairs generated bodies with headers.

## Risks
Callers must supply the minus tree, not the plus tree, and must preserve the returned position list because downstream org/report scripts depend on it.

## Test/Build Signals
Compatibility with `context_rule` and passing regressions are the relevant signals.
