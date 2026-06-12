# Research: sources/automake/lib/Automake/Variable.pm

## Purpose
Implements Automake’s variable-definition engine: conditional storage, append semantics, recursive expansion, requirement checking, generated helper variables, and formatted Makefile output.

## Important APIs/Data Structures
Exports diagnostics helpers plus the main API surface: `var`, `rvar`, `vardef`, `rvardef`, `variables`, `define`, `scan_variable_expansions`, `check_variable_expansions`, `variable_delete`, `variables_dump`, `set_seen`, `require_variables`, `variable_value`, `output_variables`, and `transform_variable_recursively`. Core state includes `%_variable_dict`, `%_primary_dict`, `%_hooks`, `@_var_order`, generated-variable caches `%_gen_varname`/`%_gen_varname_n`, helper append counter `$_appendvar`, and recursion marker `$_traversal`.

## Control Flow
`define` is the central state machine. It validates names and portability, normalizes comments, looks up or creates the variable, then branches across three cases: direct append to an existing matching definition, conditional append via synthesized `am__append_N` helper variables, or first assignment/redefinition via a new `Automake::VarDef`. Output paths are split between `output` for one variable and `output_variables` for all variables in owner order. Recursive consumers (`value_as_list_recursive`, `traverse_recursively`, `_do_recursive_traversal`, `transform_variable_recursively`) walk nested `$(...)`/`${...}` references, track conditions, detect recursive loops, optionally expand inner filename fragments, and can synthesize shared helper variables for transformed results.

## Dependencies
Uses `Automake::Item`, `Automake::VarDef`, `Automake::DisjConditions`, `Automake::Condition`, `Automake::Wrap`, `Automake::General`, `Automake::Configure_ac`, and channel modules. It also depends on macro-discovery helpers like `find_configure_ac` from outside this subset.

## Integration Points
This module is the variable counterpart to `Automake::Rule`; both rely on `Item.pm` and condition algebra. `Automake::Wrap::makefile_wrap` drives pretty/sorted output formatting. `Automake::Options` and configure-derived variables feed into requirement checks and ownership transitions. Generated helper variable names such as `am__append_N` become actual Makefile artifacts in Automake output.

## Risks
The conditional `+=` path is complex and correctness-sensitive: helper variable reuse must preserve append order and coverage analysis must catch undefined branches. Recursive expansion can explode or loop without the traversal guard, and semantics depend on distinguishing full-variable references from variable references embedded inside filenames. Regex-based portability checks intentionally allow some GNU-make extensions with warnings, so the system can preserve nonportable constructs rather than reject them outright.

## Test/Build Signals
The file contains many explicit diagnostic paths that double as behavioral requirements: non-POSIX variable names, `:=`, escaped `\#`, missing required configure macros, conditional-definition unsupported cases, recursive variable loops, and user-overrides of Automake-owned variables. The helper-variable protocol (`am__append_N`) and `output_variables` owner ordering are strong build-generation signals. Shipping is declared by `sources/automake/lib/Automake/local.mk`.
