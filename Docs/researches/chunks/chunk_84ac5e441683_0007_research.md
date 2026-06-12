# Chunk Research: chunk_84ac5e441683_0007

Source path: `sources/gcc/gcc/cp/parser.cc`  
Line range: 50001-57877

## Scope

This chunk is the final 7,877-line tail of the C++ parser implementation. It begins inside the worker for OpenMP loop-nest structured-block marking, then contains complete parser/finalizer entry points for:

- OpenMP/OpenACC loop constructs, combined constructs, target/data constructs, declaration pragmas, metadirectives, assumptions, `dispatch`, `requires`, `error`, and `interop`.
- OpenACC `routine` deferred handling.
- Transactional memory statements, expressions, function transaction blocks, and cancellation.
- General pragma dispatch for C++ parsing.
- The external `c_parse_file` parser entry point.
- Abbreviated/fully implicit function template parameter synthesis.
- The `extern "C"` diagnostic helper and generated GTY include.

The chunk is not a standalone subsystem: most expression, declaration, clause, and statement parsers are defined earlier in `parser.cc`, and most semantic finishers are in C/C++ frontend OpenMP, OpenACC, transaction, template, and declaration code outside this chunk.

## APIs And Entry Points

Visible helper APIs for OpenMP loop body surgery:

- `find_structured_blocks(tree *tp, tree inner)` recursively searches `BIND_EXPR`, `STATEMENT_LIST`, `TRY_FINALLY_EXPR`, and `CLEANUP_STMT` bodies for a placeholder. When the placeholder is found inside a statement list that contains extra statements, it calls the previous-chunk `insert_structured_blocks` helper to wrap intervening code in `OMP_STRUCTURED_BLOCK` markers.
- `substitute_in_tree(tree *context, tree orig, tree repl, bool flatten)` and `substitute_in_tree_walker` replace placeholder trees with built statement/block subtrees. They optionally merge nested `BIND_EXPR`s and remove redundant empty `BIND_EXPR`s outside template parsing.
- `fixup_blocks_walker` rebuilds `BLOCK_SUPERCONTEXT`, `BLOCK_CHAIN`, and `BLOCK_SUBBLOCKS` links after loop-body tree rewrites.
- `cp_parser_omp_for_loop(cp_parser *, enum tree_code code, tree clauses, tree *cclauses, bool *if_p)` parses and builds canonical OpenMP/OpenACC loop nests for `OMP_FOR`, `OMP_SIMD`, `OMP_LOOP`, `OMP_DISTRIBUTE`, `OMP_TASKLOOP`, `OACC_LOOP`, `OMP_TILE`, and `OMP_UNROLL`.

OpenMP executable construct parsers include:

- Loop and combined-loop forms: `cp_parser_omp_loop`, `cp_parser_omp_simd`, `cp_parser_omp_for`, `cp_parser_omp_distribute`, `cp_parser_omp_taskloop`, `cp_parser_omp_tile`, and `cp_parser_omp_unroll`.
- Structured-block forms: `cp_parser_omp_parallel`, `cp_parser_omp_master`, `cp_parser_omp_masked`, `cp_parser_omp_sections`, `cp_parser_omp_single`, `cp_parser_omp_scope`, `cp_parser_omp_task`, `cp_parser_omp_taskgroup`, and `cp_parser_omp_teams`.
- Standalone/utility forms: `cp_parser_omp_taskwait`, `cp_parser_omp_taskyield`, `cp_parser_omp_groupprivate`, `cp_parser_omp_threadprivate`, `cp_parser_omp_cancel`, `cp_parser_omp_cancellation_point`, `cp_parser_omp_interop`, `cp_parser_omp_nothing`, and `cp_parser_omp_error`.
- Target/data forms: `cp_parser_omp_target`, `cp_parser_omp_target_data`, `cp_parser_omp_target_enter_data`, `cp_parser_omp_target_exit_data`, and `cp_parser_omp_target_update`.
- Dispatch: `cp_parser_omp_dispatch_body` and `cp_parser_omp_dispatch`.

OpenMP declarative/meta APIs include:

- `cp_parser_omp_declare_simd`, `cp_parser_late_parsing_omp_declare_simd`, `cp_finish_omp_declare_variant`, and `cp_parser_omp_declare` for deferred `declare simd`/`declare variant`, including equivalent attribute syntax replay.
- `cp_maybe_parse_omp_decl(tree decl, tree d)` for parsing `omp::decl` deferred tokens attached to declarations.
- `handle_omp_declare_target_clause`, `cp_parser_omp_declare_target`, `cp_parser_omp_begin`, and `cp_parser_omp_end` for explicit and scoped declare-target/declare-variant/assumes state.
- `cp_parser_omp_context_selector`, `cp_parser_omp_context_selector_specification`, and `cp_parser_omp_assumption_clauses` for context selectors and assumption clauses.
- `analyze_metadirective_body` and `cp_parser_omp_metadirective` for metadirective candidate collection, lexer replay, and variant construction.
- `cp_parser_omp_declare_reduction_exprs`, `cp_parser_omp_declare_reduction`, and `cp_parser_omp_declare_mapper` for user-defined reductions and mappers.
- `cp_parser_omp_requires` for translation-unit-level `requires`.

OpenACC APIs include:

- Runtime constructs: `cp_parser_oacc_cache`, `cp_parser_oacc_data`, `cp_parser_oacc_host_data`, `cp_parser_oacc_enter_exit_data`, `cp_parser_oacc_loop`, `cp_parser_oacc_compute`, `cp_parser_oacc_update`, and `cp_parser_oacc_wait`.
- Declarative constructs: `cp_parser_oacc_declare`, `cp_parser_oacc_routine`, `cp_parser_late_parsing_oacc_routine`, and `cp_finalize_oacc_routine`.

Pragma and parser frontend APIs include:

- `cp_parser_omp_construct` routes OpenMP/OpenACC statement pragmas to the construct-specific parser after context-independent checks.
- `cp_parser_pragma(cp_parser *, enum pragma_context, bool *if_p)` is the normal pragma dispatcher for C++ parsing. It consumes the `CPP_PRAGMA` token, validates context, handles OpenMP/OpenACC/GCC pragmas, and invokes generic C pragma handlers for external pragmas.
- `pragma_lex` and `pragma_lex_discard_to_eol` expose tokens to pragma handlers. In preprocess-only mode, `maybe_read_tokens_for_pragma_lex` fills the parser lexer buffer on demand.
- `cp_parser_initial_pragma` special-cases `#pragma GCC pch_preprocess` before normal lexer construction.
- `c_parse_file` is the translation-unit parse entry point used by the C++ frontend.

Transactional memory APIs include `cp_parser_txn_attribute_opt`, `cp_parser_transaction`, `cp_parser_transaction_expression`, `cp_parser_function_transaction`, and `cp_parser_transaction_cancel`.

Implicit template helpers include `make_generic_type_name`, `maybe_start_implicit_template`, `synthesize_implicit_template_parm`, `finish_fully_implicit_template`, and `abort_fully_implicit_template`.

## Control Flow

OpenMP loop parsing is centered on `cp_parser_omp_for_loop`. It first derives the expected loop count from `collapse`, OpenACC `tile`, OpenMP `sizes`, or `ordered(n)` clauses, validates `ordered >= collapse`, and rejects non-canonical starts with `cp_parser_next_tokens_can_be_canon_loop`. It initializes an `omp_for_parse_data` object on the stack, installs it as `parser->omp_for_parse_state`, and calls `cp_parser_omp_loop_nest` from the previous chunk to recursively parse loop levels.

After loop-nest parsing, `cp_parser_omp_for_loop` rewrites the temporary parse shape. The parser initially builds nested init/body blocks in source order. The chunk then:

- Inserts `OMP_STRUCTURED_BLOCK` markers around intervening code by searching body blocks for later init placeholders.
- Substitutes inner body blocks into outer body placeholders, and inner init blocks into outer init placeholders.
- Calls `finish_omp_for` to construct the actual `OMP_FOR`-family node.
- Checks binding-expression references in intervening code with `c_omp_check_loop_binding_exprs`.
- Splices the `OMP_FOR` node into the init-block tree, calls `finish_omp_for_block` for non-OpenACC loops, repairs `BLOCK` links when not processing templates, and finally adds either the rewritten init block or the standalone result statement.

Combined OpenMP constructs follow a repeated pattern. The outer parser appends a directive word to `p_name`, extends an allowed clause mask, peeks for a following construct keyword, optionally allocates a local `tree cclauses[C_OMP_CLAUSE_SPLIT_COUNT]`, parses nested clauses, and surrounds nested parsing with `begin_omp_structured_block`/`finish_omp_structured_block` and `cp_parser_begin_omp_structured_block`/`cp_parser_end_omp_structured_block`. Split clauses are produced by `cp_omp_split_clauses`, which delegates to `c_omp_split_clauses` and then `finish_omp_clauses` for each split set.

Target constructs branch early on subkeywords. `target teams`, `target parallel`, and `target simd` recurse into their nested construct parsers and then build/finalize an enclosing target node. Plain `target` parses all target clauses, synthesizes `map(always,tofrom)` clauses for `in_reduction`, instantiates mappers outside template parsing, calls `finish_omp_clauses`, adjusts map clauses, parses a structured block, and calls `finish_omp_target`. `target data`, `target enter data`, `target exit data`, and `target update` perform directive-specific clause validation before building standalone or structured-block target nodes.

OpenACC compute flow mirrors OpenMP combined constructs but uses OpenACC clause masks and finishers. `kernels`, `parallel`, and `serial` can combine with `loop`; in that case `cp_parser_oacc_loop` splits loop and compute clauses via `c_oacc_split_loop_clauses` and parses the loop through `cp_parser_omp_for_loop` with code `OACC_LOOP`.

Metadirective parsing is token-replay based. `cp_parser_omp_metadirective` parses `when`, `otherwise`, and deprecated `default` clauses, categorizes each candidate directive, stores synthetic pragma tokens plus clause tokens, optionally records the shared body tokens with `analyze_metadirective_body`, then reparses each candidate in a temporary lexer. Each parse creates an `OMP_METADIRECTIVE` variant. Outside template parsing it tries `omp_early_resolve_metadirective` and expands a resolved candidate immediately.

`declare simd` and `declare variant` also use deferred token replay. `cp_parser_omp_declare_simd` stores pragma token caches until the next declaration is parsed. `cp_parser_late_parsing_omp_declare_simd` replays those caches after function declarator parsing, turning clauses into declaration attributes. The same late function can convert `omp::directive` attributes into synthetic pragma tokens and parse them through the same paths.

`cp_parser_pragma` is the central context-sensitive switch. It rejects executable OpenMP directives in loop intervening code, rejects OpenMP inside `constexpr` functions, clears pending `declare simd` state before unrelated pragmas, enforces compound/statement/external context constraints, dispatches OpenMP/OpenACC statement constructs through `cp_parser_omp_construct`, handles GCC loop pragmas by stacking `ivdep`/`unroll`/`novector` and then parsing an iteration statement, and falls back to `c_invoke_pragma_handler` for generic external pragmas.

Transactional memory flow is localized. Transaction statement and function parsers save `parser->in_transaction`, parse optional attributes/noexcept, set a new transaction bitmask while parsing the body, and restore the old value. `cp_parser_transaction_cancel` validates `flag_tm`, relaxed/outer nesting, and then emits a TM abort call.

Implicit template parameter synthesis starts when placeholder function parameters require an abbreviated template. `synthesize_implicit_template_parm` calls `maybe_start_implicit_template`, temporarily moves to the template parameter scope, creates an artificial type template parameter named `auto:N`, attaches any constraint, updates `current_template_parms`, records implicit constraints, restores the entry function-parameter scope, and returns the synthesized declaration/index. `finish_fully_implicit_template` and `abort_fully_implicit_template` close or unwind this synthesized template scope.

## State

Parser state mutated in this chunk includes:

- `parser->omp_for_parse_state`: temporarily points at stack `omp_for_parse_data` during canonical loop parsing. It carries loop vectors, placeholders, original range-for declarations/inits, clause split arrays, depth counters, perfect-nesting/intervening-code flags, and failure state.
- `parser->omp_attrs_forbidden_p`: set while parsing some OpenMP structured bodies to diagnose mixing OpenMP attribute and pragma syntax on the same statement.
- `parser->omp_declare_simd`: points to a stack `cp_omp_declare_simd_data` while one or more `declare simd`/`declare variant` pragmas wait for the immediately following function declaration.
- `parser->oacc_routine`: points to stack `cp_oacc_routine_data` while `#pragma acc routine` waits for a function declaration or stores named-routine clauses.
- `parser->omp_metadirective_state`: temporarily points to metadirective body labels and a unique region number while reparsing each variant.
- `parser->in_transaction`: tracks lexical transactional-memory nesting and relaxed/outer bits.
- `parser->lexer` and lexer flags such as `in_pragma`, `in_omp_attribute_pragma`, and `in_omp_decl_attribute`: temporarily replaced for deferred token replay and attribute-as-pragma parsing.
- `parser->implicit_template_scope`, `parser->implicit_template_parms`, `parser->fully_implicit_function_template_p`, and `parser->num_template_parameter_lists`: maintain abbreviated function template synthesis state.

Global/frontend state touched here includes:

- `omp_requires_mask`: records `requires` clauses and marks target/offload use so later ordering diagnostics can be emitted.
- `scope_chain->omp_declare_target_attribute`, `scope_chain->omp_declare_variant_attribute`, and `scope_chain->omp_begin_assumes`: stacks for scoped `begin`/`end` OpenMP directives.
- `current_binding_level`, `current_template_parms`, `processing_template_decl`, `current_function_decl`, `current_class_type`, `current_namespace`, and symbol-table/offload state (`g->have_offload`, `offload_vars`) during declaration directives and implicit template construction.
- `generic_parm_count`: monotonically increments synthesized placeholder template parameter names.
- Static locals `already_called` in `c_parse_file` and `metadirective_region_count` in `cp_parser_omp_metadirective`.

Tree state produced here uses GCC frontend tree nodes such as `OMP_FOR`, `OMP_SIMD`, `OMP_LOOP`, `OMP_DISTRIBUTE`, `OMP_TASKLOOP`, `OMP_TEAMS`, `OMP_TARGET_*`, `OMP_SECTIONS`, `OMP_SINGLE`, `OMP_SCOPE`, `OMP_TASK`, `OMP_DISPATCH`, `OMP_METADIRECTIVE`, `OACC_*`, `TRANSACTION_EXPR`-related nodes, `BIND_EXPR`, `STATEMENT_LIST`, and declaration attributes.

## Dependencies

This chunk depends heavily on earlier parser infrastructure in the same file:

- Token APIs: `cp_lexer_peek_token`, `cp_lexer_consume_token`, `cp_lexer_nth_token_is`, save/rollback token APIs, lexer push/pop helpers, and pragma-kind decoding.
- Generic parsing APIs: expression, statement, declaration, type-id, declarator, initializer, attributes, template, and compound-statement parsers.
- OpenMP clause parsers defined earlier: `cp_parser_omp_all_clauses`, `cp_parser_oacc_all_clauses`, individual clause parsers, `cp_parser_omp_var_list`, and map/list helpers.
- Loop parsing from the previous chunk: `cp_parser_omp_loop_nest`, `cp_parser_next_tokens_can_be_canon_loop`, `check_omp_intervening_code`, range-for helpers, and the beginning of `insert_structured_blocks`.

Semantic dependencies outside this chunk include:

- OpenMP/OpenACC finishers and validators: `finish_omp_for`, `finish_omp_for_block`, `finish_omp_clauses`, `finish_omp_parallel`, `finish_omp_task`, `finish_omp_target`, `finish_omp_construct`, `finish_oacc_data`, `finish_oacc_host_data`, `c_finish_omp_*`, `c_omp_adjust_map_clauses`, `c_omp_instantiate_mappers`, `c_omp_split_clauses`, `c_oacc_split_loop_clauses`, `cp_check_omp_declare_reduction`, and `cp_check_omp_declare_mapper`.
- OpenMP context/trait helpers: `omp_lookup_tss_code`, `omp_lookup_ts_code`, `omp_check_context_selector`, `omp_context_selector_matches`, `omp_merge_context_selectors`, `omp_early_resolve_metadirective`, and `c_omp_categorize_directive`.
- GCC tree/block/scope helpers: `cp_walk_tree`, `push_stmt_list`, `pop_stmt_list`, `add_stmt`, `begin_omp_structured_block`, `finish_omp_structured_block`, `begin_omp_parallel`, `pushdecl`, `build_lang_decl`, `tree_cons`, `chainon`, `vec_safe_*`, `bitmap_*`, and `symtab_node`.
- Transactional memory helpers: `begin_transaction_stmt`, `finish_transaction_stmt`, `build_transaction_expr`, `parse_tm_stmt_attr`, `build_tm_abort_call`, and TM flags.
- Template helpers: `begin_scope`, `finish_template_type_parm`, `process_template_parm`, `combine_constraint_expressions`, `finish_member_template_decl`, and `end_template_decl`.
- PCH/preprocessor and pragma interfaces: `cp_lexer_get_preprocessor_token`, `c_common_pch_pragma`, `c_invoke_pragma_handler`, and `pragma_lex` consumers.

## Risks And Edge Cases

- The chunk starts mid-function. The visible `find_structured_blocks` logic depends on the previous-chunk `insert_structured_blocks` implementation preserving statement-list iterator validity and correctly wrapping intervening statements.
- `cp_parser_omp_for_loop` stores a pointer to stack parse data in `parser->omp_for_parse_state`. Every exit must restore `save_data`; early returns do this for parse failure, but future edits must keep that invariant.
- Loop-nest tree surgery is fragile: placeholder substitution, BIND flattening, `finish_omp_for_block`, and `fixup_blocks_walker` must preserve cleanup points, lexical scopes, range-for variables, and template BIND_EXPRs. The code deliberately avoids flattening likely-template BIND_EXPRs with null vars.
- Combined directive clause splitting relies on the correct `C_OMP_CLAUSE_SPLIT_*` index for each nested construct. A wrong index can silently attach clauses to the wrong OpenMP region.
- Several combined constructs allocate local `cclauses_buf` arrays and pass pointers through nested parser calls. Those arrays are valid only during the recursive parse; returned trees must not retain pointers to the array itself.
- `flag_openmp` versus `flag_openmp_simd` behavior is subtle. Many parsers skip full OpenMP constructs when `!flag_openmp` but still permit SIMD-only paths.
- Target data validation mutates or removes map clauses while iterating through a linked list. Incorrect `pc` handling could skip clauses or leave invalid map kinds.
- `omp_requires_mask` has ordering constraints. Target constructs in this chunk mark target use; later `requires` clauses can become invalid based on lexical order.
- Attribute-syntax OpenMP directives are replayed through synthetic lexers. Lexer flag restoration, source-position restoration, and buffer truncation are critical to avoid parsing later source under the wrong pragma/attribute mode.
- Metadirective parsing replays the same body tokens for multiple candidate directives. Any candidate parser that leaves unconsumed tokens without an error violates the post-parse assertion. Label renaming/state is tied to `parser->omp_metadirective_state`.
- `cp_parser_omp_dispatch` extracts `depend` clauses into a synthetic `OMP_TASK` but does not unlink them from `OMP_DISPATCH_CLAUSES` in the visible loop. Downstream handling must tolerate that linked-list sharing or another chunk must remove/ignore duplicates.
- `cp_finish_omp_declare_variant` contains detailed argument-index and interop-list encoding in declaration attributes. It depends on function parameter lists being available and stable; templates and dependent variants defer some checks.
- `cp_parser_omp_declare_reduction` reparses cached combiner/initializer tokens for multiple types and for class-scope pending inline definitions. Obstack cleanup, lexer push/pop, and function-scope/class-scope distinctions are easy to regress.
- `cp_parser_oacc_declare` treats namespace-scope and block-scope declarations differently and mutates `DECL_ATTRIBUTES`/offload symbol state. Local extern alias handling is explicitly called out in comments as questionable.
- `cp_parser_pragma` performs context diagnostics before skipping to EOL. Any new pragma case needs to choose a return value consistently: `true` when a statement was or should be considered consumed, `false` for declaration/standalone no-statement continuation.
- Transaction expression parsing sets `parser->in_transaction` before it knows whether the next expression was consumed as a `noexcept` condition or as the transaction body. Error recovery depends on restoring this state on all paths.
- Fully implicit template synthesis rewires `current_binding_level` chains. Error recovery through `abort_fully_implicit_template` must reconstruct the scope chain exactly or later declaration parsing will operate in the wrong scope.

## Unresolved Cross-Chunk References

- Lines before 50001 contain the definitions of `insert_structured_blocks`, `cp_parser_omp_loop_nest`, canonical loop init/condition/increment parsers, and `omp_for_parse_data` comments that fully explain the loop parser state used here.
- Earlier OpenMP clause parsers define the exact grammar, tree shapes, and duplicate-clause diagnostics for all clause masks used in this chunk.
- Earlier parser sections define `cp_parser_statement`, declaration parsing, expression parsing, template parsing, lexer save/replay helpers, and attribute parsing that are called throughout this chunk.
- OpenMP/OpenACC semantic finishers and validators are outside this file or outside this chunk, so this report cannot confirm final lowering semantics for constructed `OMP_*`/`OACC_*` trees.
- `cp_finalize_omp_declare_simd` and `cp_ensure_no_omp_declare_simd` are defined near the beginning of `parser.cc`; they complete the deferred-declare lifecycle visible here.
- `cp_finalize_oacc_routine` is visible here, but calls to it from normal declaration/function parsing occur earlier in the file.
- The C/OpenMP directive classification table `c_omp_directives` and enum definitions for `PRAGMA_OMP_*`, `PRAGMA_OACC_*`, `C_OMP_DIR_*`, and clause split indices are outside this chunk.
- Generated GTY details from `gt-cp-parser.h` are included at EOF but generated elsewhere.
