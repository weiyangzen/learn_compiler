# Research: sources/coccinelle/tools/spgen/source/meta_variable.mli

## Purpose
Defines the abstract metavariable representation and the operations needed by the rest of `spgen`.

## Important APIs/Data Structures
- Abstract `type t`
- Constructors and accessors: `make`, `get_rule`, `get_name`, `tostring_mv`
- Inheritance helper `inherit_rule`
- Output helpers `print`, `print_list`
- Extraction entry point `extract`

## Control Flow
The interface presents two responsibilities: making/manipulating metavariable records and extracting them from an `Ast0` minus rule.

## Dependencies
Depends on `Ast0_cocci.rule` for extraction.

## Integration Points
Used by rule generation, script-rule generation, and user-input parsing.

## Risks
Because the representation is abstract, callers cannot repair extraction mistakes themselves; correctness depends on the implementation covering all needed AST cases.

## Test/Build Signals
Compilation plus end-to-end generated-output tests are the practical validation surface.
