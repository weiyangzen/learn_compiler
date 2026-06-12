# Chunk Research: chunk_8c6c3832b704_0003

Source path: `sources/gcc/gcc/c/c-parser.cc`
Line range: 16734-25821

## Scope

This chunk is the central C front-end parser implementation for many OpenACC and OpenMP clauses and the first large group of executable directives. It starts in the OpenACC/OpenMP variable-list helper area, parses most clause syntaxes, dispatches clause names through `c_parser_oacc_all_clauses` and `c_parser_omp_all_clauses`, builds OpenACC constructs such as `cache`, `data`, `declare`, `enter/exit data`, `host_data`, `loop`, `kernels`, `parallel`, `serial`, `routine`, `update`, and `wait`, and implements standalone OpenMP directives such as `allocate`, `atomic`, `barrier`, `critical`, `depobj`, and `flush`. The end of the chunk covers OpenMP scan/doacross loop-body support and canonical loop parsing for `loop`, `simd`, and `for`, then stops inside the beginning of `c_parser_omp_master`.

The code is parser-facing rather than a stable external API. Its outputs are GCC `tree` nodes, clause chains, declaration attributes, parser-state mutations, diagnostics, and calls into semantic finishers such as `c_finish_omp_clauses`, `c_finish_omp_for`, `c_finish_omp_atomic`, and OpenACC/OpenMP construct finishers.

## APIs And Entry Points

- `struct omp_dim` records parsed array-section dimensions with `low_bound`, `length`, source `loc`, and whether the original syntax had no colon.
- `c_parser_omp_variable_list` is the shared variable-list parser. It handles identifiers, predefined function identifiers, component references, array references/sections, depend/affinity expression fallback, and map-lvalue normalization into `OMP_ARRAY_SECTION` nodes.
- `c_parser_omp_var_list_parens` wraps variable-list parsing with required parentheses and special-cases `parser->in_omp_decl_attribute`.
- OpenACC clause helpers include `c_parser_oacc_data_clause`, `c_parser_oacc_data_clause_deviceptr`, `c_parser_oacc_single_int_clause`, `c_parser_oacc_shape_clause`, `c_parser_oacc_simple_clause`, `c_parser_oacc_clause_async`, `c_parser_oacc_clause_tile`, `c_parser_oacc_clause_wait`, and `c_parser_oacc_compute_clause_self`.
- OpenMP clause helpers in this range cover default, first/private/shared/lastprivate/copyin/copyprivate, if/final/indirect, numeric clauses, defaultmap, use/is/has device pointer/address, order/bind/ordered/schedule/proc_bind/dist_schedule/device/device_type, reduction/linear/aligned/allocate/uses_allocators, affinity/depend/doacross/iterators, map/from/to, interop/init/use/destroy/detach/dyn_groupprivate, safelen/simdlen/nontemporal, full/partial, novariants/nocontext, branch/cancel-kind/order-kind, nogroup/untied, num_teams/thread_limit, priority/hint/filter.
- `c_parser_oacc_all_clauses` and `c_parser_omp_all_clauses` are the primary clause dispatchers. They convert pragma clause tokens into clause trees, validate each clause against a directive-specific mask, optionally finish clauses, and consume pragma end-of-line tokens.
- OpenACC construct parsers in this chunk are `c_parser_oacc_cache`, `c_parser_oacc_data`, `c_parser_oacc_declare`, `c_parser_oacc_enter_exit_data`, `c_parser_oacc_host_data`, `c_parser_oacc_loop`, `c_parser_oacc_compute`, `c_parser_oacc_routine`, `c_finish_oacc_routine`, `c_parser_oacc_update`, and `c_parser_oacc_wait`.
- OpenMP standalone/structured parsers include `c_parser_omp_allocate`, `c_parser_omp_atomic`, `c_parser_omp_barrier`, `c_parser_omp_critical`, `c_parser_omp_depobj`, and `c_parser_omp_flush`.
- Loop and scan APIs include `c_parser_omp_section_scan`, `c_parser_omp_structured_block_sequence`, `c_parser_omp_scan_loop_body`, `c_parser_omp_next_tokens_can_be_canon_loop`, `c_parser_omp_loop_nest`, `c_parser_omp_for_loop`, `omp_split_clauses`, `c_parser_omp_loop`, `c_parser_omp_simd`, and `c_parser_omp_for`.
- Directive-specific clause masks are defined for OpenACC data/declare/enter-exit/host_data/loop/compute/routine/update/wait and OpenMP critical/loop/simd/for.

## Control Flow

Clause parsing is mostly a two-stage flow. Directive parsers first build an allowed-clause bitmask and call either `c_parser_oacc_all_clauses` or `c_parser_omp_all_clauses`. Those dispatchers repeatedly parse clause names, call a clause-specific helper, remove clauses that are not permitted by the current mask, and finish the final chain unless the caller asked to split or delay finishing.

`c_parser_omp_variable_list` is the foundational list parser. Normal clause lists resolve names with `lookup_name`, report undeclared variables, then optionally parse member selections and array-section brackets. For `depend` and `affinity`, it temporarily copies tokens for one locator/expression into an `auto_vec`, swaps `parser->tokens` and `parser->tokens_avail`, attempts identifier/section parsing, and falls back to expression parsing when the locator is not a simple list item. For map-style lvalue parsing, it enables `c_omp_array_section_p`, parses an expression, marks it read, and rewrites `ARRAY_REF`, `INDIRECT_REF`, and nested `OMP_ARRAY_SECTION` forms into a normalized section nest before building an `OMP_CLAUSE_MAP`, `TO`, or `FROM` clause.

OpenACC data-like clauses map user spelling to `GOMP_MAP_*` kinds after variable-list parsing. `copyin(readonly: ...)` and `cache(readonly: ...)` add readonly flags. `deviceptr` deliberately uses an `OMP_CLAUSE_ERROR` variable-list pass, then validates each item as a variable with pointer type before producing `GOMP_MAP_FORCE_DEVICEPTR` clauses.

Most scalar clauses follow a repeated pattern: require parentheses, parse an expression, apply lvalue-to-rvalue conversion, fold with `c_fully_fold`, validate type or constness, check duplicates, build an `OMP_CLAUSE_*`, fill the clause-specific operand, and chain it onto the list. Positive/non-negative numeric clauses often attempt constant diagnostics by folding a comparison against zero and warning before substituting a conservative value.

OpenMP modifier-heavy clauses use raw-token lookahead to disambiguate syntax before consuming tokens. `if` detects directive-name modifiers including multi-token target forms. `map`, `to`, `from`, `affinity`, `depend`, `uses_allocators`, `linear`, `init`, `dyn_groupprivate`, and `prefer_type` all inspect balanced token sequences to distinguish modifiers from list items, then attach iterator scopes, mapper sentinels, memory-space/traits data, or modifier flags to newly built clauses.

OpenACC construct parsers consume clauses and then either build a standalone statement or parse a following structured block/loop. `data`, `host_data`, and compute constructs start an OpenMP-style parallel block with `c_begin_omp_parallel`, parse a structured block, and call the relevant OpenACC finisher. `loop` calls the shared OpenMP canonical-loop parser. `kernels`, `parallel`, and `serial` have a special path for an immediately following `loop` token, splitting loop clauses from enclosing compute clauses.

`c_parser_oacc_declare` validates each parsed map clause against declaration context. It rejects array sections, checks scope and global/local constraints, detects duplicate OpenACC declare-target attributes, attaches either `omp declare target` or `omp declare target link`, and updates offload bookkeeping for global bindings. Local declarations also emit an `OACC_DECLARE` statement.

`c_parser_oacc_routine` supports both named `routine(name)` pragmas and unnamed pragmas that must immediately precede one function declaration or definition. It parses routine clauses, reverses them for diagnostics, validates the referred declaration is a function, and delegates to `c_finish_oacc_routine`, which verifies compatibility, rejects use-after-definition/use, writes routine dimension attributes, and adds `omp declare target`.

`c_parser_omp_allocate` parses a parenthesized allocate list followed by optional `allocator(...)` and `align(...)` clauses. It validates scope, forbids function parameters, rejects duplicate allocate attributes, enforces static-variable allocator restrictions, walks allocator expressions to ensure referenced variables were declared earlier and not modified between the declaration and allocate directive, and stores an `omp allocate` attribute on each variable.

`c_parser_omp_atomic` is a large grammar recognizer for OpenACC/OpenMP atomic forms. It first parses atomic clauses such as read/write/update/capture/compare/weak/fail, memory order, and hint. It then normalizes default memory order from `omp_requires_mask`, validates incompatible orders for read/write, parses the statement or structured block, recognizes update operators, assignment-update forms, capture old/new forms, and OpenMP compare forms with conditional expressions or `if` statements. Successful parses call `c_finish_omp_atomic` with the selected atomic code, operator, operands, memory order, capture target, compare result target, swapped flag, and weak flag.

`c_parser_omp_depobj` parses the depobj lvalue expression, then one of `depend`, `destroy`, or `update` clauses. `depend` reuses the normal depend-clause parser and finishes its clauses immediately. `destroy(depobj)` checks lvalueness and warns if the destroy argument differs from the main depobj expression. `update` records a dependence kind for the semantic finisher.

Scan and loop parsing are recursive. `c_parser_omp_for_loop` derives the required loop count from `collapse`, OpenACC `tile`, OpenMP `sizes`, or `ordered(n)`, initializes an `omp_for_parse_data` record, and calls `c_parser_omp_loop_nest`. Each loop-nest level parses a canonical `for`, records decl/init/cond/incr into vectors, and then either recurses into the next loop, parses braced intervening code, or parses the final loop body. Declared iteration variables are pulled out of nested `BIND_EXPR`s and re-pushed around the final `OMP_FOR`. After semantic finishing, it checks iterator-variable misuse and intervening-code bindings, folds loop bounds/increments, moves invalid `lastprivate` clauses out of composite parallel clauses, and installs final loop clauses.

`c_parser_omp_loop_nest` also recognizes OpenMP loop transformation constructs (`tile`, `unroll`) and C23 standard attributes that represent OpenMP directives. It validates that transformations generate enough canonical loops for the current collapse/ordered depth. `c_parser_omp_scan_loop_body` parses the special two-part loop body around `#pragma omp scan`, builds two `OMP_SCAN` nodes, and attaches inclusive/exclusive scan clauses to the second part.

`c_parser_omp_for`, `c_parser_omp_simd`, and `c_parser_omp_loop` are wrappers around the shared loop parser. They append directive names to the mutable `p_name` buffer, extend allowed clause masks, optionally split composite construct clauses with `omp_split_clauses`, open a compound statement wrapper, parse the canonical loop, close the block, and add the wrapper statement. `c_parser_omp_for` additionally recognizes `for simd`, handles `flag_openmp_simd` without full OpenMP, and adjusts `nowait`, `ordered`, and `linear` permissions for composite contexts.

## State And Data Dependencies

- `parser->tokens` and `parser->tokens_avail` are temporarily replaced while parsing `depend` and `affinity` locators. Correct restoration is essential because the outer parser continues with the original pragma token stream.
- `parser->in_omp_decl_attribute` changes variable-list behavior so declaration attributes can synthesize a single clause directly from the current declaration.
- `parser->omp_attrs_forbidden_p` is set while parsing a structured block under OpenMP/OpenACC to avoid nested OpenMP attribute misuse.
- `parser->omp_for_parse_state` is the shared recursive loop-nest state. This chunk reads and writes `declv`, `initv`, `condv`, `incrv`, `pre_body`, `bindings`, `for_loc`, `count`, `depth`, `want_nested_loop`, `in_intervening_code`, `fail`, `inscan`, `saw_intervening_code`, and `code`; the structure definition is earlier in the file.
- Global/parser-side flags include `c_omp_array_section_p`, `c_in_omp_for`, `in_statement`, `flag_openmp`, `flag_openmp_simd`, `flag_isoc99`, `omp_requires_mask`, `current_function_decl`, `cur_stmt_list`, and `parser->error`.
- Clause chains are singly linked through `OMP_CLAUSE_CHAIN`. Many helpers return the new chain head and treat `list` as a boundary for modifying only newly parsed clauses.
- Iterator modifiers push a temporary scope and attach the resulting block into `TREE_VEC_ELT(iterators, 5)` after `pop_scope`; consumers store the iterator vector either in `OMP_CLAUSE_ITERATORS` or inside a `TREE_LIST` wrapping `OMP_CLAUSE_DECL`.
- OpenACC declare/routine code mutates declaration attributes (`DECL_ATTRIBUTES`), declaration usage state, offload flags (`symtab_node::offloadable`, `g->have_offload`, `offload_vars`), and routine dimension attributes.
- Atomic parsing uses many temporary operands (`lhs`, `rhs`, `v`, `r`, `lhs1`, `rhs1`, unfolded forms) and uses `c_tree_equal` heavily to prove grammar equivalence between parsed lvalues and the memory expression required by the OpenMP atomic grammar.
- Loop parsing owns implicit compound scopes for each `for` depth and moves iteration declarations out of those scopes into `data.bindings` so the final `OMP_FOR` has the binding shape expected by later lowering.

## Dependencies

- Token and parser utilities from earlier code: `c_parser_peek_token`, `c_parser_peek_2nd_token`, raw nth-token lookahead, balanced raw-token checks, `matching_parens`, `c_parser_require`, `c_parser_consume_token`, `c_parser_consume_pragma`, pragma EOL skipping, expression parsers, declaration parsers, statement parsers, and standard attribute parsers.
- Name/type and expression helpers: `lookup_name`, `undeclared_variable`, `groktypename`, `pushdecl`, `push_scope`, `pop_scope`, `convert_lvalue_to_rvalue`, `default_function_array_read_conversion`, `default_function_array_conversion`, `c_objc_common_truthvalue_conversion`, `c_fully_fold`, `mark_exp_read`, `lvalue_p`, `non_lvalue`, `build_modify_expr`, `build_component_ref`, `build_indirect_ref`, `build_array_ref`, and `build_omp_array_section`.
- OpenMP/OpenACC semantic finishers and validators: `c_finish_omp_clauses`, `c_finish_omp_for`, `c_finish_omp_atomic`, `c_finish_omp_barrier`, `c_finish_omp_critical`, `c_finish_omp_depobj`, `c_finish_omp_flush`, `c_finish_oacc_data`, `c_finish_oacc_host_data`, `c_finish_oacc_wait`, `c_finish_omp_construct`, `c_oacc_split_loop_clauses`, `c_omp_split_clauses`, `c_omp_reduction_lookup`, `c_omp_reduction_id`, `c_omp_check_loop_iv`, `c_omp_check_loop_binding_exprs`, and OpenACC routine validators/builders.
- GCC tree infrastructure: `tree`, `TREE_CODE`, `TREE_OPERAND`, `TREE_TYPE`, `build_omp_clause`, `build_tree_list`, `tree_cons`, `make_tree_vec`, `make_node`, `build_int_cst`, `fold_build2_loc`, `protected_set_expr_location`, `OMP_CLAUSE_*` accessors, `OMP_FOR_*` accessors, `BIND_EXPR_*`, `BLOCK_VARS`, and declaration/type predicates.
- Diagnostics depend on `error_at`, `warning_at`, `inform`, `c_parser_error`, `gcc_rich_location`, fix-it insertion/replacement/removal, and OpenMP deprecation warning options.
- Directive and clause identity depends on enums and tables defined elsewhere: `pragma_omp_clause`, `pragma_kind`, `omp_clause_code`, `tree_code`, `gomp_map_kind`, `omp_clause_defaultmap_kind`, `omp_clause_depend_kind`, `omp_clause_doacross_kind`, `omp_memory_order`, clause masks, and `omp_clause_code_name`.

## Risks And Edge Cases

- `c_parser_omp_variable_list` swaps parser token buffers for `depend` and `affinity`. Most successful paths restore them before the next list item, but early parse errors inside this temporary-token mode are subtle and must preserve token ownership and `tokens_avail` invariants.
- The map-lvalue normalization rewrites already parsed expression trees into `OMP_ARRAY_SECTION` nests. It handles several forms (`OMP_ARRAY_SECTION`, `ARRAY_REF`, `INDIRECT_REF`, `COMPOUND_EXPR`, conversions) but relies on tree shapes produced by earlier expression parsing; new expression tree forms could be silently under-normalized.
- Several helpers validate duplicate clauses before or after parsing but intentionally allow or only warn for duplicates in some cases (`bind`, `dist_schedule`). Later semantic finishers must tolerate those policy differences.
- Many clause parsers recover by skipping to a closing parenthesis. When nested modifiers have their own parenthesis groups, a malformed modifier can cause coarse recovery and hide following clause tokens.
- Iterator modifier parsing pushes a scope before fully validating all syntax. Most error paths pop the scope when `iterators` is non-null, but maintenance changes could easily leak or double-pop scopes.
- Raw-token lookahead is used to distinguish modifiers from identifiers in `map`, `to`, `from`, `uses_allocators`, `linear`, and related clauses. These paths are sensitive to token indexing, balanced-sequence counting, and keywords that are still raw `CPP_NAME` tokens.
- `c_parser_oacc_declare` uses one `error` flag for all clauses and only applies attributes inside the per-clause loop when `!error`. Once an earlier clause sets the flag, later otherwise-valid clauses are not attributed.
- `c_parser_oacc_wait` uses `strcpy (p_name, " wait")` instead of appending to the existing pragma name buffer; this may be intentional because the caller has already initialized a name, but it is a visible inconsistency with nearby `strcat` usage.
- `c_parser_omp_allocate` reports several per-variable errors using `OMP_CLAUSE_LOCATION (nl)` rather than the current clause `c`; if list items have different source locations, diagnostics may point at the head item.
- Atomic parsing is highly grammar-sensitive. It depends on `c_tree_equal` to prove that syntactically separate expressions refer to the same memory location; expressions with side effects, conversions, or equivalent but differently shaped trees may reject even if semantically equivalent.
- `c_parser_omp_atomic` performs complex error recovery for structured blocks and optional extra scopes. Missing braces or semicolons can drive multiple skip paths, so parser synchronization is a key regression risk.
- Canonical loop parsing temporarily sets `in_statement` to forbid control flow in loop headers, then changes it again for final bodies. Any new early return in `c_parser_omp_loop_nest` must restore this state.
- `c_parser_omp_for_loop` stores `parser->omp_for_parse_state = &data`, where `data` is stack allocated. It restores the previous pointer at normal exit, but error paths inside recursive parsing must not leave the pointer escaped after return.
- Loop transformation handling in `c_parser_omp_loop_nest` fills remaining decl/init/cond/incr vector entries with `NULL_TREE` after a transformation. Later finishers must interpret those nulls consistently.
- The chunk ends inside `c_parser_omp_master`, so the control flow for `master taskloop` and subsequent OpenMP construct parsers is incomplete here.

## Unresolved Cross-Chunk References

- The chunk begins after a comment already in progress; surrounding comment context and earlier OpenMP parser state definitions, including `struct omp_for_parse_data`, are outside this line range.
- Parser primitives, token structure definitions, pragma dispatch entry points, and the earlier `c_parser_pragma` switch that calls many of these functions are outside this chunk.
- Clause-name recognition via `c_parser_omp_clause_name` and the enum values for `PRAGMA_OMP_CLAUSE_*` and `PRAGMA_OACC_CLAUSE_*` are defined elsewhere.
- Many semantic finishers and validators are external to this range, so final legality of clauses, lowering behavior, and runtime mapping semantics must be connected with `c-typeck.cc`, OpenMP/OpenACC semantic code, and later lowering passes.
- `c_parser_oacc_wait_list` is used here but not defined in this chunk.
- `c_parser_omp_tile` and `c_parser_omp_unroll` are forward-declared here and called by loop transformation parsing, but their definitions are later in the file beyond this range.
- Later directive parsers for `taskloop`, `masked`, `parallel`, `sections`, `single`, `task`, `teams`, `distribute`, target constructs, declare/requires/assume/metadirective, and the main `c_parser_omp_construct` continuation are outside this chunk.
- The chunk stops midway through `c_parser_omp_master`; its remaining behavior and any interaction with `taskloop` are in the next chunk.
