# Research: sources/coccinelle/engine/pattern_c.mli

## Purpose
This interface exposes the concrete entry point for matching one SmPL rule element against one control-flow node under an inherited environment.

## Important APIs/Data Structures
- `match_re_node : string list -> Ast_cocci.rule_elem -> Control_flow_c.node -> Lib_engine.metavars_binding -> (Ast_cocci.rule_elem * Lib_engine.metavars_binding) list`
- `string list` represents disabled isomorphism names.

## Control Flow
The signature implies a single-node match that may return zero, one, or many binding environments. The result keeps the matched rule element alongside each binding, matching the style used by later engine phases.

## Dependencies
The interface depends on `Ast_cocci`, `Control_flow_c`, and `Lib_engine`, so it sits directly on the engine boundary between CFG traversal and environment propagation.

## Integration Points
Higher-level rule application code can call this API repeatedly over CFG nodes and then postprocess the returned bindings into transformation information.

## Risks
The interface does not reveal that matching is highly stateful internally and depends on external initialization of some refs. Consumers also need to understand that an empty list means failure, not an exceptional condition.

## Test/Build Signals
This function is central enough that end-to-end semantic patch tests effectively validate the interface. Compile-time compatibility is strong because the result type is consumed by downstream engine stages.
