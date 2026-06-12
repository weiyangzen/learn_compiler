# Research: sources/coccinelle/tools/spgen/source/context_rule.mli

## Purpose
Defines the external contract for generating and printing context rules derived from patch rules.

## Important APIs/Data Structures
- Abstract `type t`
- `generate` returns a generated rule plus inherited position metavariables
- `print` emits the formatted rule

## Control Flow
The interface documents the key invariants: input must be a `*/+/-` rule, `new_name` must already be validated, and generation may return multiple underlying rules bundled as one abstract value.

## Dependencies
Refers to `Detect_patch.t`, `Ast0_cocci.parsed_rule`, and `Meta_variable.t list`.

## Integration Points
This signature is the boundary used by `spgen.ml` and any tests that only need to generate or print context rules.

## Risks
Because `t` is abstract, callers depend fully on the generator to preserve ordering and printability; misuse is primarily prevented by the documented invariants.

## Test/Build Signals
Compilation verifies downstream consumers only use the supported entry points.
