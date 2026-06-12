# Research: sources/coccinelle/parsing_c/unparse_hrule.mli

## Purpose
`unparse_hrule.mli` exposes the single public entry point for generating header-rule `.cocci` output from a rule AST plus a metavariable environment.

## Important APIs/Data Structures
- `pp_rule :
    Ast_cocci.metavar list ->
    Ast_cocci.rule ->
    Ast_c.metavars_binding ->
    Common.filename ->
    unit`
  Parameters indicate:
  - local metavariable declarations to preserve,
  - the rule to transform,
  - a concrete binding environment,
  - the source filename used to derive output/header context.

## Control Flow
- No executable logic is present in the interface, but the signature communicates a single-shot batch operation:
  - consume one rule plus one binding environment,
  - write generated rule text to configured output files as a side effect,
  - return `unit`.

## Dependencies
- `Ast_cocci.metavar` and `Ast_cocci.rule` for the source semantic-patch structures.
- `Ast_c.metavars_binding` for match/substitution data.
- `Common.filename` for the source-file identifier.

## Integration Points
- Higher-level rule-generation or analysis code can call `pp_rule` without knowing about the internal header-check synthesis, typedef collection, or `Unparse_cocci` usage.
- The signature also makes clear that source-file context is required, not optional, because include/header inference depends on it.

## Risks
- Since the interface returns `unit`, callers have no structured success/failure data beyond exceptions and filesystem side effects.
- The narrow signature hides reliance on global flags for output destination and naming policy; callers must configure process state correctly before invoking it.

## Test/Build Signals
- Build confidence comes from straightforward `.ml`/`.mli` signature matching.
- Integration testing should focus on exception behavior and emitted file contents, since the API surface itself is minimal.
