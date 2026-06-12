# Research: sources/coccinelle/tools/spgen/source/user_input.mli

## Purpose
Defines the public data model and helper surface for `spgen` user metadata.

## Important APIs/Data Structures
- `Confidence` submodule
- `Rule` submodule
- Abstract `type t`
- Constructors/setters like `make`, `set_keys`, `set_comments`, `set_options`, `set_url`, `set_limits`, `add_author`, `add_rule`
- Readers `check_name`, `get_preface`, `get_rule`, `unparse`
- Format helpers `check_format_string`, `count_format_vars`

## Control Flow
The interface separates raw metadata construction from readback and serialization operations.

## Dependencies
Depends on `Meta_variable.t` through `Rule` getters.

## Integration Points
This contract is used across configuration parsing, interactive input, and script-rule generation.

## Risks
Because `t` and `Rule.t` are abstract, all callers depend on the module to preserve consistency between stored messages, format variables, and generated rule names.

## Test/Build Signals
Successful config parsing, interactive persistence, and regression output generation are the practical validation points.
