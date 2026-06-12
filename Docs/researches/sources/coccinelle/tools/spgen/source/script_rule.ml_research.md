# Research: sources/coccinelle/tools/spgen/source/script_rule.ml

## Purpose
Generates the companion `script:python` rules for `org` and `report` modes that turn matched metapositions and metavariables into user-facing messages.

## Important APIs/Data Structures
- `type t = string list * string list`
- Constants for `coccilib.org.*` and `coccilib.report.print_report`
- Helpers `line_vars`, `format_header_vars`, `format_err_msg`
- Builders `gen_org_rule`, `gen_report_rule`, `generate`

## Control Flow
The module extracts rule-specific user messages and selected metavariables, normalizes message punctuation, computes header bindings from inherited context metavariables, then emits two small Python script-rule bodies as string lists.

## Dependencies
Uses `Meta_variable`, `User_input`, and `Globals`.

## Integration Points
Called from `spgen.ml` after each context rule is generated; its output is appended as the org and report sections of the final generated file.

## Risks
The format-string logic assumes at least one generated metaposition and uses string assembly rather than structured AST output. Message formatting bugs will surface only at generated-script runtime.

## Test/Build Signals
Indirectly tested by regression comparisons and by the parseability of the full generated script under `spatch`.
