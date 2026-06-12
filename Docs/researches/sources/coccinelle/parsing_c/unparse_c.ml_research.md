# Research: sources/coccinelle/parsing_c/unparse_c.ml

## Purpose
`unparse_c.ml` is the main C output backend for Coccinelle's parsed C representation. It converts `Parse_c.toplevel2` items plus original token streams into a final text file while preserving origin spacing/comments where possible and reconciling SmPL minus/plus edits, fake AST nodes, and generated indentation.

## Important APIs/Data Structures
- `type token1 = Fake1 of Ast_c.info * Ast_c.befaft | T1 of Parser_c.token`
  First intermediate token layer combining real parser tokens with fake AST-originated tokens.
- `type min = Min of (int list * Ast_cocci.adjacency) | Ctx`
  Distinguishes removed/minus material from retained context and carries witness-tree and adjacency metadata used to coalesce deletions.
- `type token2`
  Core unparse token form:
  - `T2` wraps parser tokens with minus/context state, original token index, and optional newline hint.
  - `Fake2`, `Cocci2`, `C2`, `Comma`, `Indent_cocci2`, `Unindent_cocci2`, `EatSpace2` model synthetic output and formatting directives.
- `type token_extended`
  Mutable wrapper used by late cleanup passes (`new_tokens_before`, `remove`) without mutating the base `token2` list shape.
- `type info = CtxNL | MinNL | PlusNL | Other | Drop | Unindent | Unindent1 | Label`
  Encodes newline/indentation semantics after token pre-parsing.
- `type ppmethod = PPnormal | PPviastr`
  Controls whether a toplevel is fully re-unparsed or emitted from an existing string.
- Entry points:
  - `pp_program : (Parse_c.toplevel2 * ppmethod) list -> Common.filename -> unit`
  - `pp_program_default : Parse_c.program2 -> Common.filename -> unit`

## Control Flow
1. `pp_program`/`pp_program_default` initialize indentation defaults and delegate to `pp_program2`.
2. `pp_program2` iterates over toplevels, runs `remove_useless_fakeInfo_struct` to normalize initializer commas, then either:
   - emits the stored string directly for `PPviastr`, or
   - executes the full token pipeline for `PPnormal`.
3. Token pipeline:
   - `get_fakeInfo_and_tokens` walks the AST with `Pretty_print_c.pp_program_gen`, aligns emitted AST infos with the original parser token list, and reconstructs comments/space around origin tokens.
   - `displace_fake_nodes` repositions fake nodes with before/after payloads closer to affected code.
   - `expand_mcode` converts `token1` into `token2`, expands SmPL annotations through `Unparse_cocci.pp_list_list_any`, injects synthetic plus-code tokens, and assigns origin indices.
4. Structural cleanup and minus-aware normalization:
   - comment and whitespace classifiers (`is_space`, `is_comment`, `is_minus`, etc.) drive local correction passes.
   - `cleanup_comment_trailers`, `check_danger`, `fix_slash_slash`, `paren_space_brace`, `paren_then_brace`, and `newline_before_else` repair syntax/spacing hazards around transformed regions.
   - `remove_minus_and_between_and_expanded_and_fake1` performs the heavy minus pass: mark/delete whitespace between related removed tokens, absorb blank lines, and special-case `#ifdef` blocks.
5. Indentation analysis:
   - `parse_indentation` maps tokens into newline/control events using `token_effect`.
   - `adjust_indentation` builds before/after indentation maps from context newlines and retabs plus-generated newlines with `plus_search_in_maps` and `context_search_in_maps`.
6. Final formatting cleanup:
   - `adjust_eat_space`, `adjust_before_semicolon`, `adjust_after_paren`, `paren_to_space`, `drop_end_comma`, `drop_space_at_endline`.
   - `remove_minus_and_between_and_expanded_and_fake2` drops remaining minus tokens after spacing decisions are complete.
   - `add_space`, `fix_tokens`, and `add_newlines` reinsert spacing/newlines and apply line-width-driven comma wrapping.
7. `print_all_tokens2` emits either debug-marked token classes or the final text, honoring exclusion annotations by replacing hidden tokens with whitespace of matching shape.

## Dependencies
- `Common` for list utilities, profiling, output helpers, regex helpers, and logging wrappers.
- `Token_helpers` (`TH`) for token inspection, string extraction, origin/expanded checks, and token-info access.
- `Ast_c`, `Ast_cocci`, `Parser_c`, `Parse_c` for AST, SmPL annotation, token, and toplevel structures.
- `Pretty_print_c` for AST traversal that exposes leaf infos/tokens during reconstruction.
- `Unparse_cocci` for rendering SmPL plus/context fragments attached to C tokens.
- `Visitor_c` for AST normalization (`remove_useless_fakeInfo_struct`).
- Flag modules (`Flag_parsing_c`, `Flag`) for debugging, indentation width, sgrep mode, and verbosity behavior.
- `Token_annot` for output exclusion ranges.

## Integration Points
- Called by higher-level transformation/output code through `pp_program` and `pp_program_default`.
- Consumes SmPL annotations attached to `Ast_c.info` (`Ast_c.mcode_of_info`, `cocci_tag`) and therefore sits at the boundary between transformed C ASTs and textual output.
- Calls back into `Unparse_cocci` when plus code or metavariable-rendered fragments must be interleaved with C tokens.
- Relies on `Pretty_print_c` to enumerate AST leaf infos consistently with the parser token stream; mismatches trigger hard failures (`"WEIRD: unparsing not finished"` and related assertions).

## Risks
- The module is highly stateful and pass-ordered; many later passes assume earlier ones have preserved minus tokens, newline hints, or origin indices exactly.
- A large amount of logic is heuristic: blank-line removal around braces, slash-slash comment repair, danger cleanup for multidecls, and indentation inheritance can all regress on unusual C/C++ constructs.
- Fail-fast paths are common for unexpected token/annotation combinations, especially around expanded tokens, fake infos, and indentation control markers.
- `remove_minus_and_between_and_expanded_and_fake1` and `adjust_indentation` encode subtle semantics in ad hoc list traversals; they are likely maintenance hotspots.
- The code mixes C and C++ tokens (`<:`, `:>`, access specifiers, templates), so behavior can be fragile when grammar coverage changes upstream.

## Test/Build Signals
- The file exposes no unit tests or inline assertions beyond runtime checks and `failwith`/`Impossible`.
- Build-time signal is primarily interface compatibility with `unparse_c.mli` and downstream callers.
- Runtime confidence depends on end-to-end parse-transform-unparse workflows succeeding on representative C/C++ inputs, especially cases involving:
  - minus/plus adjacency,
  - comments and preprocessor lines,
  - struct/enum initializer commas,
  - indentation-sensitive regenerated blocks,
  - token exclusion annotations.
