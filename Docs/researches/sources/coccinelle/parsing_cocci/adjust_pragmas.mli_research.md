# Research: sources/coccinelle/parsing_cocci/adjust_pragmas.mli

## Purpose
This interface exposes the AST0 pragma/comment relocation pass as a single normalization function.

## Important APIs/Data Structures
- `process : Ast0_cocci.rule -> Ast0_cocci.rule`: consumes a parsed semantic-patch rule and returns the same rule shape with adjusted pragma/comment attachment metadata.

## Control Flow
- The contract is pipeline-oriented: parse a rule, call `process`, and continue with later AST0 consumers.
- Internal attachment heuristics and AST walking remain hidden in the implementation.

## Dependencies
- `Ast0_cocci.rule`: the pass operates entirely on the AST0 semantic-patch representation.

## Integration Points
- Intended for parser/post-parser normalization stages that need comments and directives attached to canonical nodes.
- The narrow interface makes this pass easy to slot into a transform pipeline without exposing AST0 traversal helpers.

## Risks
- The interface provides no configurability for partial or context-specific pragma adjustment.
- If other stages need insight into what moved, they cannot get it from the current API.

## Test/Build Signals
- The implementation must provide this exact value to compile.
- Runtime confidence depends on downstream parsing and transformation behavior rather than on dedicated tests declared here.

