# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/newRuleSyntax.ml

## Purpose
`newRuleSyntax.ml` lowers Menhir’s newer rule syntax into the older parameterized-rule representation. It resolves puns, checks pattern linearity, introduces bindings for rich patterns, and desugars point-free or implicit-return forms into traditional semantic actions.

## Important APIs/data structures
The main exported API is `rule`. Internally, the central data structure is `context`, which accumulates reversed producers, user-visible variable names, delayed action bindings, tuple arguments for point-free actions, and `~`-pattern positions. Key helpers are `resolve_puns`, `check_linearity`, `pattern`, `bv`, `parameter`/`nested_parameter`, `extend`, `production_aux`, `production`, and `productions`.

## Control flow
The transformation begins by resolving top-level `~` puns into explicit variable bindings, then checks that all user-bound variables are linear. As it descends a sequence expression, it extends the context per producer: simple variable patterns bind directly, while complex patterns create synthetic semantic-value variables and deferred `Action.bind` wrappers. Terminal forms are desugared differently: traditional actions are validated and wrapped with accumulated bindings, point-free actions become IL applications over the collected tuple, and a trailing singleton symbol becomes `x = e; {x}`.

## Dependencies
It depends on `Stretch`, `Syntax`, `ParserAux`, `Positions`, `IL`, `CodeBits`, `Action`, `Parameters`, `Settings`, `Error`, and `Misc`.

## Integration points
This pass must run before anonymous-rule elimination, because nested nontrivial expressions are converted into `ParameterAnonymous` rules. The resulting `parameterized_rule` feeds the older grammar pipeline, including partial grammar joining and later action/keyword transformations.

## Risks
The context logic is subtle: variable ordering, tuple construction, and delayed bindings must stay aligned with producer order. The file comment explicitly says it is stage-2-only and requires bootstrap awareness. Warnings around `~` usage indicate semantics that could be easily changed accidentally during refactors.

## Test/build signals
Successful bootstrap builds are an explicit signal for this module. Grammars using puns, tuple patterns, point-free actions, and anonymous subrules are especially relevant regression cases.
