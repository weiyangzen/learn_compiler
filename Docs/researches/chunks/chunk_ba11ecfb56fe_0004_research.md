# Chunk Research: chunk_ba11ecfb56fe_0004

Source path: `sources/gcc/gcc/c/c-parser.cc`
Line range: 25822-31417

## Scope Overview

This chunk is the tail of GCC's C parser implementation. It starts in the middle of OpenMP `master` parsing, then covers many OpenMP construct, declarative, metadirective, assumption, target/offload, and taskloop parsers. It ends with GCC transactional-memory statement/expression parsing, the top-level C parser entry points, RTL body parsing, and inclusion of generated GC metadata.

The chunk is heavily coupled to earlier parser helpers in the same file: OpenMP clause parsers, structured-block and loop parsers, pragma dispatch, expression parsing, declaration parsing, and C front-end semantic finishers. It primarily builds and mutates GCC `tree` nodes and parser state rather than introducing independent data structures.

## APIs and Entry Points

### OpenMP Construct Parsers

- `c_parser_omp_masked(location_t, c_parser *, char *, omp_clause_mask, tree *, bool *)`
  - Parses `#pragma omp masked` and combined `masked taskloop`.
  - Updates the textual pragma name buffer with `" masked"` and extends the clause mask with `OMP_MASKED_CLAUSE_MASK`.
  - When combined with `taskloop`, delegates to `c_parser_omp_taskloop`, wraps it in a compound statement under full OpenMP, then builds an `OMP_MASKED` with `c_finish_omp_masked`.
  - Splits combined clauses with `omp_split_clauses` when `cclauses` is provided and marks `OMP_MASKED_COMBINED`.

- `c_parser_omp_interop(c_parser *)`
  - Parses standalone `#pragma omp interop`.
  - Builds an `OMP_INTEROP` node, attaches parsed clauses, and adds it to the current statement list.

- `c_parser_omp_ordered(c_parser *, pragma_context, bool *)`
  - Parses structured `ordered`, `ordered depend`, and `ordered doacross`.
  - Returns whether a structured block was consumed or the caller should continue parsing.
  - Enforces compound-statement context for `depend`/`doacross` forms.

- `c_parser_omp_sections_scope(location_t, c_parser *)`
  - Parses the braced body of `sections`, scanning for `section` pragmas and creating `OMP_SECTION` entries inside an `OMP_SECTIONS` node.
  - Handles an initial implicit section if the body does not begin with `#pragma omp section`.

- `c_parser_omp_sections(location_t, c_parser *, char *, omp_clause_mask, tree *)`
  - Parses clauses for `sections`, handles combined-clause splitting, parses the section scope, and attaches `OMP_SECTIONS_CLAUSES`.

- `c_parser_omp_parallel(location_t, c_parser *, char *, omp_clause_mask, tree *, bool *)`
  - Parses `parallel` and combined forms:
    - `parallel for`
    - `parallel masked`
    - `parallel master`
    - `parallel loop`
    - `parallel sections`
  - Starts an OpenMP parallel block with `c_begin_omp_parallel`, delegates to the nested construct parser, finishes with `c_finish_omp_parallel`, and sets `OMP_PARALLEL_COMBINED` where appropriate.
  - Special-cases `parallel masked` and `parallel master` so the combined flag is set only if the nested masked/master itself consumed a combined `taskloop`.

- `c_parser_omp_single(location_t, c_parser *, bool *)`
  - Builds `OMP_SINGLE`, parses clauses, parses a structured block, and adds the statement.

- `c_parser_omp_scope(location_t, c_parser *, bool *)`
  - Builds `OMP_SCOPE`, parses clauses, parses a structured block, and adds the statement.

- `c_parser_omp_dispatch_body(c_parser *)`
  - Parses the required dispatch body expression: either a target function call or an assignment whose RHS is a target function call.
  - Builds a `MODIFY_EXPR` for assignment form and returns either a `CALL_EXPR`, `MODIFY_EXPR`, or `error_mark_node`.

- `c_parser_omp_dispatch(location_t, c_parser *)`
  - Parses `#pragma omp dispatch`, extracts `depend` clauses into a synthetic empty `OMP_TASK`, parses the dispatch body, wraps the actual target call in `IFN_GOMP_DISPATCH`, and stores the original expression in `OMP_DISPATCH_BODY`.

- `c_parser_omp_task(location_t, c_parser *, bool *)`
  - Parses task clauses, starts a task block, parses one statement, and returns `c_finish_omp_task`.

- `c_parser_omp_taskwait(c_parser *)`
  - Parses `taskwait`.
  - If clauses are present, represents it as an empty `OMP_TASK` carrying those clauses; otherwise calls `c_finish_omp_taskwait`.

- `c_parser_omp_taskyield(c_parser *)`
  - Parses pragma EOL and emits `c_finish_omp_taskyield`.

- `c_parser_omp_taskgroup(location_t, c_parser *, bool *)`
  - Parses `taskgroup` clauses and structured body, then calls `c_finish_omp_taskgroup`.

- `c_parser_omp_cancel(c_parser *)`
  - Parses cancel clauses and calls `c_finish_omp_cancel`.

- `c_parser_omp_cancellation_point(c_parser *, pragma_context)`
  - Requires the second word `point`, enforces compound-statement context, parses clauses, and calls `c_finish_omp_cancellation_point`.

- `c_parser_omp_distribute(location_t, c_parser *, char *, omp_clause_mask, tree *, bool *)`
  - Parses `distribute`, plus combined `distribute simd` and `distribute parallel ...`.
  - For combined forms, parses the nested construct in a temporary compound statement and creates an outer `OMP_DISTRIBUTE` node.
  - For standalone form, delegates to `c_parser_omp_for_loop` with `OMP_DISTRIBUTE`.

- `c_parser_omp_teams(location_t, c_parser *, char *, omp_clause_mask, tree *, bool *)`
  - Parses `teams`, plus combined `teams distribute` and `teams loop`.
  - Builds `OMP_TEAMS`, attaches split teams clauses, records body, and marks `OMP_TEAMS_COMBINED` for combined forms.

- `c_parser_omp_target_data(location_t, c_parser *, bool *)`
  - Parses `target data` clauses, instantiates mappers, finishes clauses, adjusts map clauses, validates map kinds, requires at least one effective mapping or device pointer/address clause, and builds `OMP_TARGET_DATA`.

- `c_parser_omp_target_update(location_t, c_parser *, pragma_context)`
  - Parses `target update`, rejects statement-only context, requires at least one `to` or `from` clause, records target use in `omp_requires_mask`, and emits `OMP_TARGET_UPDATE`.

- `c_parser_omp_target_enter_data(location_t, c_parser *, pragma_context)`
  - Requires the keyword `data`, rejects statement-only context, records target use, parses and validates map clauses, rewrites `tofrom` variants to `to`, and emits `OMP_TARGET_ENTER_DATA`.

- `c_parser_omp_target_exit_data(location_t, c_parser *, pragma_context)`
  - Requires `data`, rejects statement-only context, records target use, parses and validates map clauses under `C_ORT_OMP_EXIT_DATA`, rewrites `tofrom` variants to `from`, and emits `OMP_TARGET_EXIT_DATA`.

- `c_parser_omp_target(c_parser *, pragma_context, bool *)`
  - Main target parser. Handles:
    - Combined `target teams`
    - Combined `target parallel`
    - Combined `target simd`
    - `target data`
    - `target enter data`
    - `target exit data`
    - `target update`
    - Standalone structured `target`
  - For combined `target teams`, evaluates `num_teams` and `thread_limit` expressions on the host by creating `TARGET_EXPR` temporaries and adding firstprivate clauses to the target split.
  - Validates allowed map kinds and sets `cfun->has_omp_target = true`.

- `c_parser_omp_taskloop(location_t, c_parser *, char *, omp_clause_mask, tree *, bool *)`
  - Parses `taskloop` and combined `taskloop simd`.
  - Removes `in_reduction` from allowed clauses when combined under `parallel master`.
  - Delegates loops to `c_parser_omp_for_loop`, with post-processing by `c_finish_taskloop_clauses`.

- `c_parser_omp_tile_sizes(c_parser *, location_t)`
  - Parses `sizes(...)` for `tile`, requires positive integral constants, normalizes bad values to `1`, and returns an `OMP_CLAUSE_SIZES` clause.

- `c_parser_omp_tile(location_t, c_parser *, bool *)`
  - Parses `tile sizes(...)`, then parses an `OMP_TILE` loop.

- `c_parser_omp_unroll(location_t, c_parser *, bool *)`
  - Parses `unroll` clauses and an `OMP_UNROLL` loop.

- `c_parser_omp_nothing(c_parser *)`
  - Consumes `#pragma omp nothing` and its EOL.

- `c_parser_omp_error(c_parser *, pragma_context)`
  - Parses OpenMP `error` clauses: `at`, `severity`, and `message`.
  - For `at(execution)`, emits a runtime `GOMP_error` or `GOMP_warning` call and enforces compound-statement and non-intervening-code restrictions.
  - For compile-time form, emits a front-end diagnostic immediately.

- `c_parser_omp_assumption_clauses(c_parser *, bool)`
  - Parses assumption clauses used by `assume`, `assumes`, and `begin assumes`.
  - Handles `holds`, `absent`, `contains`, `no_openmp`, `no_openmp_constructs`, `no_openmp_routines`, `no_parallelism`, and implementation-extension `ext_*` clauses.
  - For `assume`, `holds(expr)` emits an internal `IFN_ASSUME` call.

- `c_parser_omp_assume(c_parser *, bool *)`
  - Parses assumption clauses and a structured block.

- `c_parser_omp_assumes(c_parser *)`
  - Consumes pragma and parses assumption clauses without a structured block.

- `analyze_metadirective_body(c_parser *, vec<c_token> &, vec<tree> &)`
  - Captures body tokens and visible labels for metadirective variants, tracking brace and parenthesis nesting.

- `c_parser_omp_metadirective(c_parser *, bool *)`
  - Parses `metadirective` variants, context selectors, directive alternatives, and optional body tokens.
  - Replays candidate directives through the normal pragma parser using temporary token buffers.
  - Builds `OMP_METADIRECTIVE` variants, attempts early resolution with `omp_early_resolve_metadirective`, and either expands or emits the metadirective node.

- `c_parser_omp_construct(c_parser *, bool *)`
  - Main parser dispatch for most OpenMP and OpenACC executable constructs in this chunk.
  - Consumes the pragma, switches on `pragma_kind`, delegates to the specific parser, and asserts non-unknown expression locations for emitted statements.

- `c_parser_omp_groupprivate(c_parser *)`
  - Parses variables and `device_type` clauses for OpenMP 6.0 `groupprivate`, but currently only emits `sorry_at`.

- `c_parser_omp_threadprivate(c_parser *)`
  - Parses `threadprivate` variable lists and marks valid global complete variables as thread-local with `C_DECL_THREADPRIVATE_P`.

### OpenMP Declarative Parsers

- `c_parser_omp_declare_simd(c_parser *, pragma_context)`
  - Collects one or more adjacent `declare simd` or `declare variant` pragmas as token vectors.
  - Requires an immediately following function declaration or definition, with special handling for external and compound contexts.

- `c_parser_omp_context_selector(c_parser *, omp_tss_code, tree)`
  - Parses one selector within a context selector set.
  - Supports scores, identifier/name-list/expression/clause-list properties, unknown selector warnings, and conversion of `simd` declare clauses to numeric properties.

- `c_parser_omp_context_selector_specification(c_parser *, tree)`
  - Parses `set={selector,...}` groups and returns a trait set list.

- `c_finish_omp_declare_variant(c_parser *, tree, tree)`
  - Finalizes `declare variant` after the base function is known.
  - Resolves the variant function, parses `match`, `adjust_args`, and `append_args`, merges enclosing begin-declare-variant contexts, checks type compatibility, and writes `omp declare variant base` / `omp declare variant variant args` attributes.

- `c_finish_omp_declare_simd(c_parser *, tree, tree, vec<c_token> *)`
  - Replays collected declaration pragma tokens after the target function declaration is parsed.
  - Adds `omp declare simd` attributes or calls `c_finish_omp_declare_variant`.

- `omp_start_variant_function(c_declarator *, tree)`
  - Helper for `begin declare variant`. Finds the identifier declarator, mangles it with `omp_mangle_variant_name`, mutates the declarator in place, and returns the original base name.

- `omp_finish_variant_function(tree, tree, tree)`
  - Validates the variant definition against the base declaration, adds declare-variant attributes, marks the variant as non-public/non-COMDAT, and records the construct selector.

- `c_maybe_parse_omp_decl(tree, tree)`
  - Parses an `omp::decl` attribute token vector if it names `threadprivate`, `groupprivate`, `allocate`, or `declare target`.
  - Builds a synthetic pragma token stream, installs it in `parser->tokens`, sets `parser->in_omp_decl_attribute`, and invokes `c_parser_pragma`.

- `c_parser_omp_declare_target(c_parser *)`
  - Parses `declare target` list, clauses, or deprecated begin-style form.
  - Applies attributes to declared functions/variables, updates offloading state, checks link/to conflicts, and records host/nohost/indirect function attributes.

- `c_parser_omp_begin(c_parser *)`
  - Parses `begin declare target`, `begin declare variant`, and `begin assumes`.
  - Pushes current state onto `current_omp_declare_target_attribute`, `current_omp_declare_variant_attribute`, or `current_omp_begin_assumes`.
  - For unmatched or invalid `begin declare variant` contexts, skips the full begin/end region.

- `c_parser_omp_end(c_parser *)`
  - Parses `end declare target`, `end declare variant`, and `end assumes`.
  - Pops matching state vectors and diagnoses missing or pragma/attribute syntax mismatches.

- `c_parser_omp_declare_mapper(c_parser *, pragma_context)`
  - Parses `declare mapper`, validates file/block scope, mapper name, type, variable, and map clauses.
  - Builds an `OMP_DECLARE_MAPPER` statement and records it under the mapper declaration's `DECL_INITIAL`.

- `c_parser_omp_declare_reduction(c_parser *, pragma_context)`
  - Parses `declare reduction`.
  - Supports operator and identifier reductions, multiple type names, combiner expression, and optional initializer.
  - For multiple types, stores remaining pragma tokens and replays them for each type.
  - Builds synthetic function context and artificial `omp_out`, `omp_in`, `omp_priv`, and `omp_orig` variables to parse and validate combiner/initializer expressions.

- `c_parser_omp_declare(c_parser *, pragma_context)`
  - Dispatches `declare simd`, `declare reduction`, `declare mapper`, `declare target`, and `declare variant`.

- `c_parser_omp_requires(c_parser *)`
  - Parses `requires` clauses, updates global `omp_requires_mask`, rejects duplicates and lexical-order violations after target/offloading/atomic use.

- `c_finish_taskloop_clauses(tree)`
  - Removes invalid taskloop reductions whose stripped element type is zero-sized or variable-sized, emitting diagnostics.

### Transactional Memory and File-Level Parsing

- `c_parser_transaction_attributes(c_parser *)`
  - Parses GNU or standard attributes for transaction constructs.

- `c_parser_transaction(c_parser *, rid)`
  - Parses `__transaction_atomic` and `__transaction_relaxed` statements.
  - Updates `parser->in_transaction`, parses a compound statement, and either finishes the transaction or diagnoses disabled `flag_tm`.

- `c_parser_transaction_expression(c_parser *, rid)`
  - Parses transaction expressions, creates `TRANSACTION_EXPR`, marks relaxed expressions, and restores transaction parser state.

- `c_parser_transaction_cancel(c_parser *)`
  - Parses `__transaction_cancel`, validates `flag_tm`, relaxed/outer/nesting restrictions, and emits `build_tm_abort_call`.

- `c_parse_file(void)`
  - Creates an initial stack parser for possible PCH preprocessing, migrates it to GC storage, initializes EH cleanup support when needed, and parses the translation unit.

- `c_init_preprocess(void)`
  - Creates a minimal parser for preprocessing-time `pragma_lex`.

- `c_parser_parse_rtl_body(c_parser *, char *)`
  - Consumes the braced source region of a `__RTL` function body, tracks nested braces, records source locations, asks the RTL reader to reread that file range, and runs RTL passes.

## Control Flow

The dominant pattern is pragma-specific recursive descent:

1. The main executable construct dispatcher `c_parser_omp_construct` consumes a pragma and switches on `pragma_kind`.
2. Specific parsers parse their clause lists through `c_parser_omp_all_clauses` or specialized clause-list helpers.
3. Standalone structured constructs parse a statement or structured block immediately.
4. Combined constructs append their directive name to `p_name`, OR their allowed clause bits into `mask`, allocate a `C_OMP_CLAUSE_SPLIT_COUNT` array if the caller did not provide one, delegate to the next parser, then wrap the nested result in an outer tree node.
5. When only `flag_openmp_simd` behavior is enabled and full `flag_openmp` is disabled, many OpenMP-only constructs skip to pragma EOL and return no statement, while SIMD-capable combined paths continue.

Several functions temporarily replace the parser token stream:

- `c_finish_omp_declare_simd` replays tokens collected before a function declaration.
- `c_parser_omp_declare_reduction` replays the combiner/initializer tail for each type in a multi-type declaration.
- `c_maybe_parse_omp_decl` synthesizes pragma tokens from an attribute argument.
- `c_parser_omp_metadirective` synthesizes full candidate pragma/body token streams and feeds them back through `c_parser_pragma`.

Error handling generally follows GCC parser style:

- Use `c_parser_error`, `error_at`, `warning_at`, `sorry_at`, or `inform`.
- Recover by skipping to pragma EOL, a closing delimiter, or the end of block/statement.
- Return `NULL_TREE`, `error_mark_node`, or boolean consumed-state depending on caller contract.

## State and Mutations

Important parser-local state:

- `parser->tokens` and `parser->tokens_avail` are saved and replaced during token replay.
- `parser->in_pragma` is set when parsing replayed pragma token buffers.
- `parser->omp_attrs_forbidden_p` is set before parsing bodies of `parallel` and `task`.
- `parser->in_omp_decl_attribute` marks the declaration being processed for `omp::decl`.
- `parser->in_omp_attribute_pragma` tracks attribute-syntax pragma replay and is saved/restored in metadirectives.
- `parser->omp_metadirective_state` carries label and region data while replaying metadirective variants.
- `parser->omp_for_parse_state` is consulted for `omp error at(execution)` intervening-code restrictions.
- `parser->in_transaction` tracks nested transactional-memory scope and attributes.

Important global or function state:

- `omp_requires_mask` records target/offload use and OpenMP `requires` clauses.
- `cfun->has_omp_target` is set after a valid `target`.
- `current_omp_declare_target_attribute`, `current_omp_declare_variant_attribute`, and `current_omp_begin_assumes` behave as stacks for begin/end declarative regions.
- `g->have_offload` and `offload_vars` are updated for declare-target variables/functions when offloading is enabled.
- `the_parser` is initialized and later cleared by `c_parse_file`, and initialized for preprocessing by `c_init_preprocess`.

Tree mutations:

- Clause chains are split, filtered, or rewritten in many parsers.
- `target enter/exit data` rewrite `tofrom` map kinds to directional forms.
- `target` inserts map clauses for `in_reduction`, adjusts map clauses, and removes invalid map kinds.
- `target teams` may wrap host-evaluated clause expressions in `TARGET_EXPR` and inject `OMP_CLAUSE_FIRSTPRIVATE`.
- `threadprivate` sets TLS model and `C_DECL_THREADPRIVATE_P`.
- `declare target`, `declare simd`, and `declare variant` mutate `DECL_ATTRIBUTES`.
- `declare mapper` and `declare reduction` append type-indexed entries to the helper declaration's `DECL_INITIAL`.
- `omp_start_variant_function` mutates the parsed declarator identifier before declaration creation.

## Dependencies

This chunk depends on earlier definitions in `c-parser.cc` and GCC front-end/middle-end APIs, including:

- Token and parser helpers: `c_parser_peek_token`, `c_parser_peek_nth_token`, `c_parser_consume_token`, `c_parser_consume_pragma`, `c_parser_require`, `matching_parens`, `matching_braces`, and skip helpers.
- OpenMP clause parsing: `c_parser_omp_all_clauses`, `c_parser_omp_clause_name`, `c_parser_omp_clause_map`, `c_parser_omp_var_list_parens`, `c_parser_omp_variable_list`, `omp_split_clauses`, and `omp_find_clause`.
- OpenMP body parsing: `c_parser_omp_structured_block`, `c_parser_omp_structured_block_sequence`, `c_parser_omp_for_loop`, `c_parser_omp_for`, `c_parser_omp_loop`, `c_parser_omp_simd`, `c_parser_omp_master`, `c_parser_omp_atomic`, and OpenACC parsers used by `c_parser_omp_construct`.
- Semantic finishers: `c_finish_omp_*`, `c_finish_transaction`, `c_finish_omp_clauses`, `c_omp_instantiate_mappers`, `c_omp_adjust_map_clauses`, and `c_omp_scan_mapper_bindings`.
- Trait/variant support: `omp_lookup_ts_code`, `omp_lookup_tss_code`, `make_trait_selector`, `make_trait_property`, `make_trait_set_selector`, `omp_check_context_selector`, `omp_merge_context_selectors`, `omp_context_selector_matches`, `omp_get_context_selector`, `omp_mark_declare_variant`, `omp_mangle_variant_name`, and `omp_early_resolve_metadirective`.
- GCC tree and declaration APIs: `make_node`, `build_omp_clause`, `build_decl`, `tree_cons`, `build_tree_list`, `TREE_CHAIN`, `DECL_ATTRIBUTES`, `DECL_INITIAL`, `lookup_name`, `comptypes`, `push_scope`, `pop_scope`, `push_stmt_list`, `pop_stmt_list`, `add_stmt`, and compound-statement helpers.
- Built-in and internal function support: `IFN_GOMP_DISPATCH`, `IFN_ASSUME`, `BUILT_IN_GOMP_ERROR`, `BUILT_IN_GOMP_WARNING`.
- Transactional-memory support: `parse_tm_stmt_attr`, `TM_STMT_ATTR_*`, `build_tm_abort_call`, `is_tm_may_cancel_outer`, `TRANSACTION_EXPR`.
- Offload and symbol table APIs: `symtab_node::get`, `varpool_node`, `ENABLE_OFFLOADING`, `offload_vars`.
- RTL parsing support: `read_rtl_function_body_from_file_range` and `run_rtl_passes`.

## Risks and Edge Cases

- The chunk starts inside `c_parser_omp_master`; local variables, initial clause handling, and all entry-side checks for that function are outside the requested range.
- Combined OpenMP parsing relies on caller-provided `p_name` buffers being large enough for the longest recognized combined directive. Several functions use `strcat`.
- Combined directives rely on `cclauses` split arrays; missing initialization discipline in callers would misattach clauses.
- Many parsers mutate clause chains while iterating with pointer-to-chain variables. Incorrect continuation after removal could skip clauses, though this chunk generally updates `pc` carefully.
- `c_parser_omp_dispatch` collects `depend` clauses into a synthetic `OMP_TASK` but does not remove them from `OMP_DISPATCH_CLAUSES`; later consumers must understand whether duplicated visibility is intentional.
- `c_parser_omp_dispatch_body` only accepts a limited assignment/call shape and manually reconstructs assignment expressions. More complex valid expressions may require cross-checking with OpenMP dispatch rules outside this chunk.
- Target data/enter/exit validation distinguishes invalid map kinds from absence via `map_seen` bit values. Diagnostics and return values differ between forms and can be subtle.
- `c_parser_omp_target` has a `goto check_clauses` path shared by combined and standalone target parsing. The pointer `pc` must be set before the label for all paths.
- Host pre-evaluation for combined `target teams` inserts statements and firstprivate clauses while walking clauses; downstream gimplification assumes that exact shape.
- `declare simd`/`declare variant`, `declare reduction`, `omp::decl`, and metadirective parsing all replace `parser->tokens`. Every path must restore parser state; early `goto fail` and diagnostic paths are high-risk.
- `c_finish_omp_declare_variant` temporarily mutates `TYPE_ARG_TYPES(base_type)` for `append_args` compatibility checking, then restores it. Any premature return in that window would corrupt type state; the current code restores before checking `fail`.
- `begin declare variant` can skip entire source regions with `c_parser_skip_to_pragma_omp_end_declare_variant` if the selector cannot match. That affects later declaration visibility.
- `declare reduction` creates temporary synthetic function contexts and frees `cfun->language`; incorrect cleanup would affect nested function parsing.
- `c_parser_omp_assumption_clauses` initializes bitmap obstack state but does not visibly release bitmap resources in this chunk; ownership may be global/default-obstack based.
- `c_parser_omp_metadirective` only skips the pragma on parse error and intentionally does not skip the body. Callers must remain synchronized.
- `groupprivate` is parsed but unsupported, emitting `sorry_at`; future code must complete conflict checks with implied declare-target semantics.
- Transaction parsing restores `parser->in_transaction` after parsing bodies/expressions; parse errors inside expressions still need to reach restoration paths.
- `c_parser_parse_rtl_body` assumes opening and closing braces are on separate lines from RTL content and rereads file ranges from source locations.

## Unresolved Cross-Chunk References

- Full implementation and entry behavior for `c_parser_omp_master` begins before line 25822.
- Earlier OpenMP parsers used here but not defined in this chunk include `c_parser_omp_for`, `c_parser_omp_loop`, `c_parser_omp_simd`, `c_parser_omp_atomic`, `c_parser_omp_critical`, and the OpenACC parsers.
- Clause mask definitions and clause parser internals for many clauses are outside this chunk.
- Definitions of `c_omp_directives`, directive categorization, pragma-kind registration, and OpenMP attribute state structs are outside this chunk.
- Finishers such as `c_finish_omp_parallel`, `c_finish_omp_task`, `c_finish_omp_ordered`, and target/map semantic helpers are outside this chunk.
- The parser call sites that invoke `c_finish_omp_declare_simd`, `omp_start_variant_function`, and `omp_finish_variant_function` are outside this range.
- `c_parser_translation_unit`, declaration parsing, function parsing, and statement parsing machinery called by the file-level entry points are outside this chunk.
- Generated GC metadata from `gt-c-c-parser.h` is included at the end but not visible in this source slice.
