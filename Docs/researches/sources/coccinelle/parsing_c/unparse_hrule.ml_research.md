# Research: sources/coccinelle/parsing_c/unparse_hrule.ml

## Purpose
`unparse_hrule.ml` generates `.cocci` header-check/helper rules from an existing matched rule body and metavariable environment. It synthesizes a rule file that depends on the relevant header include, excludes the defining function, declares metavariables inferred from function parameters and local rule metadata, and prints a transformed rule body via `Unparse_cocci`.

## Important APIs/Data Structures
- Mutable global state:
  - `names : (string * int ref) list` tracks per-function name counters for unique rule naming.
  - `started_files : (string * bool) list` records whether an output file already exists and whether it required a header rule.
  - `typedefs : (string * string list ref) list` accumulates emitted typedef names per output file.
  - `current_outfile : string ref` scopes typedef deduplication.
- `prefix = "_cocci_"`
  Applied to generated parameter metavariable names to avoid collisions.
- Key helpers:
  - `print_header_rule`, `print_check_rule` emit synthetic prologue rules.
  - `get_paramst` extracts `"ARGS"` parameter-list bindings from the environment.
  - `get_function_name` inspects minus/context replacement streams in the original rule to discover the relevant function metavariable.
  - `print_typedef`/`print_extra_typedefs` ensure named types referenced by parameters or bound values are declared once.
  - `rename` rewrites bound metavariable values so parameter identifiers match prefixed metavariable names.
  - `pp_meta_decl` serializes many forms of local metavariable declarations.
- Exported entry point:
  - `pp_rule : Ast_cocci.metavar list -> Ast_cocci.rule -> Ast_c.metavars_binding -> Common.filename -> unit`

## Control Flow
1. `pp_rule` extracts function parameters via `get_paramst env`.
2. It validates the rule shape, accepting only a single-body `Ast.CocciRule` whose body can be converted to a printable `anything list list`.
3. It determines the output file path from `Flag.make_hrule`, `Flag.hrule_per_file`, `srcfile`, and `Flag.dir`, and updates per-function counters to build a unique rule name.
4. On first write to an output file, `print_header_rule` emits an include rule based on the source path and records whether that succeeded.
5. `print_check_rule` emits a companion rule ensuring matches are not inside the defining function.
6. `print_metavariables`:
   - emits dependency/header prelude,
   - injects `_p` and `_f`,
   - declares prefixed metavariables for parameters,
   - prints extra typedefs discovered by traversing bound values,
   - serializes local metavariable declarations from the original rule.
7. `rename` rewrites environment values to use prefixed parameter names, then `pp_rule` inserts an `"ARGS"` binding with the generated expressions.
8. `print_start`/`print_end` wrap the body in `_f@_p(...) { <+... ...+> }`.
9. `Unparse_cocci.pp_list_list_any` renders the printable body in generation mode using simple file-writing callbacks.

## Dependencies
- `Ast_cocci` for rule/metavariable syntax and helper constructors like `make_mcode`.
- `Ast_c` for binding/value types, parameter/type structures, and pretty-print support.
- `Visitor_ast` and `Visitor_c` for traversing rules and bound C values.
- `Pretty_print_c` for rendering concrete C types/parameters/declarations when metavariables are bound.
- `Common` for file output, list helpers, and utility combinators.
- `Str` for path splitting and filename rewriting.
- `Flag` for `make_hrule`, `hrule_per_file`, and `dir` configuration.
- `Unparse_cocci` for final body rendering.

## Integration Points
- Consumes rule ASTs and match environments produced elsewhere in Coccinelle’s analysis pipeline.
- Emits standalone `.cocci` files to the directory designated by runtime flags, so it integrates with workflows that derive auxiliary semantic-patch rules from prior matches.
- Depends on `Unparse_cocci` to print the rule body, and on `Pretty_print_c`/visitor infrastructure to reflect bound C fragments back into metavariable declarations.
- Shares type and binding conventions with the rest of the parsing/transformation pipeline, especially the special `"ARGS"` parameter-list binding.

## Risks
- The module uses process-global mutable tables for counters, file state, and typedef caches; repeated or parallel invocations in the same process can interact in non-obvious ways.
- It assumes specific rule/body shapes and a specific environment key (`"ARGS"`). Unexpected match forms fail hard.
- `get_function_name` depends on AST pattern heuristics over replacement streams and can break if the rule grammar evolves.
- Typedef and identifier rewriting are partial; unsupported name forms (`QualName`, concatenated/preprocessor-built names, scripts) raise `Todo`/`failwith`.
- Output-file naming folds directories into underscores, which can collide across distinct source paths.

## Test/Build Signals
- Compiler checks the exported signature against `unparse_hrule.mli`.
- Runtime validation should exercise:
  - per-file and per-function output naming,
  - header include derivation from local and `include/...` paths,
  - repeated invocations that append to the same output,
  - parameter renaming and `"ARGS"` substitution,
  - bound-value-driven typedef emission,
  - end-to-end body printing through `Unparse_cocci`.
- The large number of explicit `failwith` cases means malformed environments or unsupported rule features surface quickly during execution.
