# Research: sources/coccinelle/parsing_cocci/data.ml

## Purpose
`data.ml` is the shared mutable state hub for SmPL parsing. It centralizes parser/lexer mode flags, metavariable-registration callbacks, script-constraint accumulators, and the special-name tables used to disambiguate C parser tokens during semantic patch parsing.

## Important APIs/Data Structures
- Parser state refs: `in_rule_name`, `in_meta`, `in_iso`, `in_generating`, `ignore_patch_or_match`, `in_prolog`, `saw_struct`, `inheritable_positions`.
- Metavariable callback refs such as `add_meta_meta`, `add_exp_meta`, `add_pos_meta`, `add_attribute_meta`, `init_rule`, and `install_bindings`.
- `all_metadecls : (string, Ast.metavar list ref) Hashtbl.t` stores metavariable declarations by rule name.
- Format/script registries: `format_metavariables`, `format_list_metavariables`, `constraint_scripts`, `non_local_script_constraints`, `fresh_id_scripts`.
- Special-name support: `nametypes`, `special_names`, `add_special_name`, `get_special_name`, `set_define_params`.

## Control Flow
- Most functions are thin state mutators around global refs and hash tables.
- `call_in_meta` temporarily toggles parser mode while evaluating a supplied callback.
- Uninitialized callback refs default to `failwith`, forcing the parser setup code to install real handlers before use.
- `add_special_name` merges repeated classifications and upgrades conflicting entries to `Ambiguous`, optionally logging through `Common.pr2`.

## Dependencies
- Depends on `Ast0_cocci`, `Ast_cocci`, and `Common`.
- Serves as infrastructure for parser actions in the `.mly` grammar and for lexer/C-parser interoperability.

## Integration Points
- Grammar actions install and call the exported callback refs while parsing metavariable declarations and special constructs.
- The C parser consults `special_names` and define-parameter state to classify identifiers.
- Script and format handling phases consume the accumulated registries after parsing completes.

## Risks
- This module is globally mutable and intentionally side-effect driven, so ordering mistakes in parser initialization can fail at runtime.
- The `failwith "uninitialized ..."` defaults make missing setup obvious, but only once execution reaches the affected path.
- Ambiguity handling for special names is heuristic; expanding language support may require revisiting its conflict policy.

## Test/Build Signals
- Little direct logic is unit-test friendly; most confidence comes from end-to-end parser tests.
- Compile-time signals are limited because callback refs erase concrete function ownership.
- Good regression coverage should include metavariable declaration parsing, special-name injection/removal, and script-constraint registration.
