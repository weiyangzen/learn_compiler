# Research: sources/coccinelle/parsing_cocci/iso_pattern.mli

## Purpose
This interface defines the public boundary of the isomorphism engine: the isomorphism data shape, the main rewrite pass, a utility for copying mcode cells, and a verbosity flag.

## Important APIs/data structures
- `type isomorphism = Ast_cocci.metavar list * Ast0_cocci.anything list list * string`: public representation of one named isomorphism.
- `apply_isos : isomorphism list -> Ast0_cocci.rule -> string -> Ast_cocci.metavar list * Ast0_cocci.rule`: rewrites a rule under a set of isomorphisms and returns extra metavariable declarations plus the rewritten rule.
- `rebuild_mcode : int option -> Visitor_ast0_types.rebuilder_rec_functions`: exported utility for deep-copying mutable mcode cells, optionally rewriting line numbers.
- `verbose_iso : bool ref`: runtime flag for detailed iso diagnostics.

## Control flow
The interface implies the following use pattern:
1. assemble a list of isomorphisms,
2. optionally configure `verbose_iso`,
3. run `apply_isos` on a parsed rule and its rule name,
4. receive the rewritten rule and any extra metavariables introduced by iso expansion.

## Dependencies
- Depends on both `Ast_cocci` and `Ast0_cocci`.
- Exposes `Visitor_ast0_types.rebuilder_rec_functions`, coupling callers of `rebuild_mcode` to the visitor framework.

## Integration points
- `apply_isos` is the parser-facing entrypoint used before later matching phases.
- Exporting `rebuild_mcode` suggests other parsing modules share the same mutable-token copy logic, not just this implementation.
- The rule-name string argument shows diagnostics and generated metavariable naming depend on caller-supplied rule identity.

## Risks
- The public isomorphism type is structural and low-level, which makes external construction possible but brittle.
- Exposing a mutable verbosity ref is simple but global; concurrent or nested uses would share state.
- `rebuild_mcode` exposes a deep internal utility that can be misused outside its intended lifecycle.

## Test/build signals
- The `.mli` sharply limits public surface despite a very large implementation, which is a good sign for integration-focused testing.
- Compile-time checking ensures the implementation continues to return both extra metavariables and the transformed rule, preserving downstream expectations.
