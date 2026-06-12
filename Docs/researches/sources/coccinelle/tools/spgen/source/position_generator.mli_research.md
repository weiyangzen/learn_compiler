# Research: sources/coccinelle/tools/spgen/source/position_generator.mli

## Purpose
Declares the position-insertion API used during context-rule synthesis.

## Important APIs/Data Structures
- `ident_pos`
- `expression_pos`
- `declaration_pos`
- `field_pos`
- `statement_pos`

## Control Flow
The signatures expose a split between always-returning identifier positioning and optional positioning for larger AST fragments that may not have a valid insertion site.

## Dependencies
Bound to `Ast0_cocci` node types and `Snapshot.t`.

## Integration Points
Imported by `rule_body.ml` and `disj_generator.ml` to request location markers without depending on implementation details.

## Risks
Callers must handle `None` for unsupported forms and preserve returned rewritten AST nodes rather than original inputs.

## Test/Build Signals
Build compatibility and end-to-end generated output are the validation signals.
