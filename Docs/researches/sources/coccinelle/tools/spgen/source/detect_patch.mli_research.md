# Research: sources/coccinelle/tools/spgen/source/detect_patch.mli

## Purpose
Publishes the patch-detection API used by the rest of `spgen`.

## Important APIs/Data Structures
- Abstract `type t`
- Constructors `make` and `make_statement_dots`
- Queries `is_patch`, `get_disj_patch`
- Filter `filter_patch_rules`

## Control Flow
The interface makes two levels visible: full-rule detection and statement-dots detection for top-level rule-body logic.

## Dependencies
Bound to `Ast0_cocci` parsed-rule and statement-dots types.

## Integration Points
Imported by `spgen.ml`, `snapshot.ml`, and `rule_body.ml`.

## Risks
Lookup is line-number based, so callers must preserve original AST line metadata when passing values around.

## Test/Build Signals
Stable compilation of consumers is the direct signal; behavioral validation is indirect through generated-output tests.
