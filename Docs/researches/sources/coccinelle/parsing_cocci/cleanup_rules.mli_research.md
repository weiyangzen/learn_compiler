# Research: sources/coccinelle/parsing_cocci/cleanup_rules.mli

## Purpose
`cleanup_rules.mli` exposes the post-processing API that prunes semantic rules based on a set of dropped dependencies. It formalizes the contract for rule cleanup after earlier dependency analysis.

## Important APIs/Data Structures
The only exported function is `cleanup_rules : Ast_cocci.rule_with_metavars list -> string list -> (Ast_cocci.rule_with_metavars list * string list)`. The input/output shape shows that the pass both transforms the rule list and may extend the dropped-rule list as a result of transitive invalidation.

## Control Flow
The signature suggests an iterative cleanup stage: callers provide the current dropped names, receive a cleaned rule list, and must use the returned dropped list for subsequent stages. Because the input and output rule containers use `rule_with_metavars`, cleanup preserves declaration context around each rule.

## Dependencies
The interface depends on `Ast_cocci.rule_with_metavars` and nothing else from the listed files directly. That places it firmly on the semantic-AST side of the parsing pipeline.

## Integration Points
This API is intended to run after `ast0toast` or any other producer of semantic rules, and after some earlier stage has determined an initial dependency failure set. It can also be chained if later passes discover additional dropped rules.

## Risks
The function’s simplicity hides nontrivial semantics: callers must understand that the returned string list is authoritative and can grow. Ignoring that updated list would leave downstream stages with stale dependency information.

## Test/Build Signals
The interface is stable and narrow, so most validation burden lies in behavior tests. Useful tests would assert both rule-list pruning and correct propagation of newly dropped rule names.
