# Research: sources/coccinelle/parsing_cocci/parse_cocci.ml

## Purpose
`parse_cocci.ml` is the main Coccinelle parsing orchestrator. It tokenizes `.cocci` files, splits minus/plus code, parses rule headers and script sections, loads includes and isomorphism files, converts `Ast0` parse trees into semantic `Ast` rules, and runs a long sequence of normalization and analysis passes before returning the processed rule set.

## Important APIs/data structures
- Public exceptions: `SMPLParseError`, `Bad_virt`.
- Entry points:
  `parse : string -> iso_files * Ast0_cocci.parsed_rule list * virtuals * metavars`
  and
  `process : string -> string option -> bool -> ...` returning parsed rules, scripts, free-variable metadata, search-token signals, and modification flags.
- Internal token-processing utilities:
  `tokens_all_full`, `tokens_all`, `split_token_stream`, `prepare_tokens`, `consume_minus_positions`, `consume_plus_positions`, `process_whitespaces`, `parse_one`.
- Rule/script parsing helpers:
  `get_rule_name`, `get_metavars`, `get_script_metavars`, `parse_iso`, `parse_iso_files`, `eval_depend`.
- Post-parse normalization flags:
  `contains_modifs`, `any_modif`, and the use of `Parse_aux.contains_string_constant`.

## Control flow
- `parse` initializes global parsing state in `Data` and `Lexer_cocci`, then recursively parses the root file plus any included files.
- The prolog is scanned first for include directives, iso file references, and virtual rule declarations.
- Each rule then flows through:
  header parsing via `get_rule_name`,
  metavariable parsing via `get_metavars`,
  token collection for the rule body,
  whitespace/pragma cleanup,
  splitting into minus and plus token streams,
  per-side parsing with different Menhir entry points depending on expression/type/id rule mode.
- Parsed `Ast0` minus/plus trees are normalized with `Top_level`, checked for inherited metavariable validity, and wrapped into `Ast0.CocciRule` or script-rule variants.
- `process` performs the semantic pipeline after `parse`:
  parse standard/local isos, run `Unitary_ast0`, convert scripts, resolve chosen isos, compute lines, adjust arity/pragmas, process function prototypes, run context-negation and type inference, insert plus code, apply isomorphisms, compute adjacency/comma/list/statement normalizations, simplify assignments, collect metas, translate `Ast0` to `Ast`, clean rules, mark `safe_for_multi_decls`, distribute disjunctions, compute free variables, push script constraints with `Re_constraints`, derive search tokens, and return summary flags.

## Dependencies
- Lexer/parser stack: `Lexer_cocci`, `Lexer_script`, `Parser_cocci_menhir`, `Lexing`.
- AST/visitor infrastructure: `Ast0_cocci`, `Ast_cocci`, `Visitor_ast`, `Visitor_ast0`, `Visitor_ast0_types`.
- Many downstream passes:
  `Parse_aux`, `Top_level`, `Check_meta`, `Unitary_ast0`, `Test_exps`, `Compute_lines`, `Arity`, `Adjust_pragmas`, `Function_prototypes`, `Context_neg`, `Type_infer`, `Insert_plus`, `Iso_pattern`, `Commas_on_lists`, `Adjacency`, `Comm_assoc`, `Single_statement`, `Simple_assignments`, `Get_metas`, `Ast0toast`, `Stmtlist`, `Cleanup_rules`, `Safe_for_multi_decls`, `Disjdistr`, `Free_vars`, `Re_constraints`, `Get_constants2`.
- Shared mutable parser state lives in `Data`, `Flag`, and `Flag_parsing_cocci`.

## Integration points
- `process` is the main gateway from source `.cocci` text into the rest of the semantic patch engine.
- `parse_one` centralizes error translation from lexer/parser/semantic exceptions into `SMPLParseError`, so callers receive normalized diagnostics.
- Isomorphism handling integrates local rule directives, globally supplied iso files, and disabled-isomorphism flags.
- Script rules are preserved separately for compilation while still participating in dependency and metavariable bookkeeping.

## Risks
- The module is highly stateful: many globals in `Data`, `Lexer_cocci`, `Flag`, and `Flag_parsing_cocci` are mutated across nested parsing flows, making reentrancy and parallel parsing risky.
- Control flow is complex and phase-ordered; subtle pass reordering could change rule semantics or position inheritance behavior.
- A mix of `failwith`, parser exceptions, and semantic exceptions means unexpected token shapes or unsupported constructs can abort parsing abruptly.
- Token rewriting for templates, pragmas, positions, and minus/plus splitting is sensitive to exact lexer output and positional metadata.

## Test/build signals
- The exposed `process` return type bundles many downstream analysis artifacts, indicating end-to-end parser integration tests are the intended validation mode.
- Debug pathways (`debug_parse_cocci`, `show_SP`, dependency image printing) suggest maintainers rely on verbose parse traces when behavior regresses.
- Since `process` invokes almost every parsing/normalization pass, successful compilation and representative `.cocci` parsing are strong build signals for this module.
