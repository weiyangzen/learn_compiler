# Research: sources/coccinelle/tools/spgen/source/context_rule.ml

## Purpose
Generates one or two context-mode rules from a patch or existing-context rule, including inherited metavariables, generated positions, and optional disjunction companion rules.

## Important APIs/Data Structures
- `type t = (Rule_header.t * Rule_body.t) list`
- `generate ~context_mode ~disj_map ~new_name ~rule_names ~rule`
- `print out l`

## Control Flow
`generate` rejects script rules, unwraps `Ast0.CocciRule`, derives the context/disjunction rule names, extracts metavariables from the minus tree, rewrites inherited rule references when necessary, extends dependencies, asks `Rule_body.generate` for generated bodies and added positions, then builds the required headers.

## Dependencies
Uses `Ast0_cocci`, `Ast_cocci`, `Meta_variable`, `Globals`, `Rule_header`, and `Rule_body`.

## Integration Points
Called from `Spgen.run` for every detected patch rule. Its output is later printed into the generated file after the transformed original script.

## Risks
Several cases hard-fail: script-rule input, missing generated positions, or unsupported internal states. Inheritance rewriting relies on naming invariants across generated rules.

## Test/Build Signals
Indirectly covered by `spgen_test.ml`, since successful generation and parsable output require valid context headers/bodies.
