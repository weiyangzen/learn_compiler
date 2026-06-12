# Research: sources/coccinelle/tools/spgen/source/script_rule.mli

## Purpose
Defines the abstract interface for building org/report companion script rules.

## Important APIs/Data Structures
- Abstract `type t`
- `generate ~meta_pos ~user_rule`
- `print_org`
- `print_report`

## Control Flow
The signature makes explicit that generation requires both generated position metavariables and rule-specific user input.

## Dependencies
Uses `Meta_variable.t list` and `User_input.Rule.t`.

## Integration Points
Consumed from `spgen.ml` during final output assembly.

## Risks
The documented invariant that `meta_pos` is non-empty is important; callers that violate it will trigger implementation assertions or failures.

## Test/Build Signals
Build compatibility and end-to-end generation tests are the relevant signals.
