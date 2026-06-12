# Chunk Research: chunk_dcdda64dbc8d_0006

Source path: `sources/gcc/gcc/cp/parser.cc`
Line range: 41042-50000

## Scope

This chunk starts inside the tail of Objective-C++ `@property` parsing, then covers Objective-C++ `@synthesize` and `@dynamic` declarations. The bulk of the chunk is the C++ parser's OpenMP/OpenACC clause and directive parsing layer: clause-name recognition, variable-list parsing, individual clause parsers, OpenACC/OpenMP clause dispatchers, structured block helpers, several standalone OpenMP directive parsers, and the front half of OpenMP loop-nest parsing. The range ends at the start of `insert_structured_blocks`, so loop-body reassembly continues in the next chunk.

## APIs and Entry Points

- `cp_parser_objc_at_synthesize_declaration` and `cp_parser_objc_at_dynamic_declaration` parse Objective-C++ property implementation directives and call `objc_add_synthesize_declaration` / `objc_add_dynamic_declaration`.
- `cp_parser_omp_clause_name` is the central lexical classifier for OpenMP/OpenACC clauses. It maps keywords and identifier strings to `pragma_omp_clause` values and consumes the clause-name token only on success.
- `check_no_duplicate_clause` is a shared validator over already-built clause chains using `omp_find_clause`.
- `cp_parser_omp_var_list_no_open` and `cp_parser_omp_var_list` are foundational variable-list parsers for OpenMP/OpenACC clauses. They build either real `OMP_CLAUSE_*` nodes or `TREE_LIST` entries for callers that need custom clause construction.
- OpenACC-specific clause parsers include data clauses, `deviceptr`, simple flag clauses, integer expression clauses, shape clauses (`gang`, `worker`, `vector`), `tile`, `wait`, `async`, and compute-form `self`.
- OpenMP clause parsers include `collapse`, `default`, `final`, `indirect`, `if`, `num_threads`, `num_tasks`, `grainsize`, `priority`, `hint`, `filter`, `defaultmap`, `order`, `bind`, `ordered`, `reduction`, `schedule`, `num_teams`, `thread_limit`, `partial`, `aligned`, `allocate`, `uses_allocators`, `lastprivate`, `linear`, `safelen`, `simdlen`, `doacross`, `detach`, `affinity`, `depend`, `from`/`to`, `dyn_groupprivate`, `map`, `device`, `dist_schedule`, `proc_bind`, `interop`, `device_type`, and `init`.
- `cp_parser_oacc_all_clauses` and `cp_parser_omp_all_clauses` are dispatchers. They loop over pragma tokens, call the appropriate clause parser, validate the directive-specific mask, and optionally call `finish_omp_clauses`.
- Structured-block helpers include `cp_parser_begin_omp_structured_block`, `cp_parser_end_omp_structured_block`, `cp_parser_omp_structured_block`, and `cp_parser_omp_structured_block_sequence`.
- Standalone directive parsers in this chunk include `cp_parser_omp_allocate`, `cp_parser_omp_atomic`, `cp_parser_omp_barrier`, `cp_parser_omp_critical`, `cp_parser_omp_depobj`, and `cp_parser_omp_flush`.
- Loop helpers include `cp_parser_omp_for_cond`, `cp_parser_omp_for_incr`, `cp_parser_omp_for_loop_init`, `cp_convert_omp_range_for`, `cp_finish_omp_range_for`, `cp_parser_omp_section_scan`, `cp_parser_omp_scan_loop_body`, `cp_parser_next_tokens_can_be_canon_loop`, and most of `cp_parser_omp_loop_nest`.

## Control Flow

- Objective-C++ property parsing recovers from malformed property attribute lists by tracking `syntax_error`, consuming commas when useful, and skipping to the closing parenthesis on error. It then parses struct-style property declarations, reverses comma-separated property chains, and registers each declaration.
- Clause-name recognition is string-switch driven. Reserved C++ keywords such as `if`, `default`, `delete`, `private`, and `for` are handled before general `CPP_NAME` identifiers.
- Variable-list parsing is intentionally broad. It handles `this`, function-name builtins, `omp_all_memory`, id-expressions with lookup, component references, array sections, map/to/from lvalue forms, tentative parsing for `depend` and `affinity`, and recovery to commas or closing parentheses.
- OpenACC and OpenMP clause dispatchers repeatedly parse a clause, compare the parsed clause kind against the allowed mask, and roll back to the previous clause chain when a clause is syntactically recognized but invalid for the current directive.
- Many clause parsers share the pattern: require `(`, parse one or more expressions or identifiers, validate duplicated clauses, build an `OMP_CLAUSE_*` node, fill clause-specific fields, link the node to the head of the clause list, and recover by skipping to the closing parenthesis.
- Modifier-heavy parsers use lookahead and tentative parsing. Examples include `allocate`, `uses_allocators`, `linear`, `from`/`to`, `map`, `depend`, `affinity`, and `init`.
- `cp_parser_omp_atomic` first parses pragma-level atomic clauses and memory-order modifiers, normalizes incompatible combinations, then parses several statement grammars for read/write/update/capture/compare forms. It uses tentative expression parsing and tree equality checks to classify valid atomic update and conditional compare forms before calling `finish_omp_atomic`.
- `cp_parser_omp_loop_nest` recursively parses canonical loop nests. It also accepts OpenMP loop transformation directives (`unroll`, `tile`) at nested-loop positions, records per-depth loop data into `parser->omp_for_parse_state`, handles range-for lowering, and stores placeholders for later loop reassembly.

## State and Invariants

- Clause lists are singly-linked `tree` chains through `OMP_CLAUSE_CHAIN`; parsers generally prepend new clauses and later semantic finishing validates and normalizes them.
- Clause parser state is carried in `cp_parser`, especially `parser->lexer`, `parser->scope`, `parser->qualifying_scope`, `parser->object_scope`, `parser->colon_corrects_to_scope_p`, `parser->colon_doesnt_start_class_def_p`, `parser->in_statement`, `parser->omp_attrs_forbidden_p`, and `parser->omp_for_parse_state`.
- `cp_parser_omp_var_list_no_open` temporarily disables colon-to-scope correction when a colon can terminate a list or denote an array section/range. It must restore the parser flag on all exits.
- OpenMP iterator modifiers introduce `sk_omp` scopes, build artificial iterator variables, store range data in `TREE_VEC`s, and later attach the block to iterator metadata.
- `map`, `to`, `from`, `depend`, and `affinity` clauses can attach iterator metadata to clause nodes. `map` can also inject synthetic push/pop mapper-name clauses around the mapped-list segment.
- `cp_parser_omp_modifier_prefer_type` serializes `prefer_type` data into an unsigned-char string tree; during template parsing it also stores unresolved integer expressions in an auxiliary `TREE_VEC`.
- `cp_parser_omp_atomic` uses `code`, `opcode`, `memory_order`, `fail`, `capture`, `compare`, `weak`, `structured_block`, `no_semicolon`, and `extra_scope` as a compact state machine over the atomic grammar.
- OpenMP loop parsing depends on `omp_for_parse_state` vectors for declarations, init/condition/increment expressions, original range-for declarations, block placeholders, body blocks, and pre-body code. Its `depth`, `count`, `want_nested_loop`, `in_intervening_code`, `fail`, `ordered_cl`, `inscan`, and `code` fields control recursion and diagnostics.

## Dependencies

- Lexer and parser infrastructure: `cp_lexer_*`, `cp_parser_*` expression/declaration helpers, `matching_parens`, `matching_braces`, tentative parse APIs, scope APIs, and statement-list APIs.
- GCC tree builders and predicates: `build_omp_clause`, `build_tree_list`, `tree_cons`, `make_tree_vec`, `build_stmt`, `build2`, `fold_non_dependent_expr`, `cp_fully_fold`, `cp_tree_equal`, `identifier_p`, `DECL_*`, `TREE_*`, and `OMP_CLAUSE_*` accessors.
- OpenMP/OpenACC semantic finishers and helpers: `finish_omp_clauses`, `finish_omp_atomic`, `finish_omp_barrier`, `c_finish_omp_critical`, `finish_omp_depobj`, `finish_omp_flush`, `finish_omp_structured_block`, `begin_omp_structured_block`, `grok_omp_array_section`, `build_omp_array_section`, and mapper/array-section handling later in semantics.
- Objective-C front-end hooks: `cp_parser_objc_struct_declaration`, `objc_add_property_declaration`, `objc_add_synthesize_declaration`, and `objc_add_dynamic_declaration`.
- Global OpenMP state and constants: `omp_requires_mask`, `OMP_REQUIRES_*`, `C_ORT_*`, `GOMP_MAP_*`, `GOMP_ASYNC_NOVAL`, `GOMP_INTEROP_IFR_*`, `omp_clause_code_name`, pragma clause enums, and OpenMP/OpenACC tree codes.
- C++ semantic helpers: name lookup, `finish_this_expr`, `process_outer_var_ref`, `outer_automatic_var_p`, `mark_exp_read`, `mark_rvalue_use`, `mark_lvalue_use`, `do_auto_deduction`, range-for lookup/lowering helpers, decomposition handling, and warning/error reporting APIs.

## Risks

- Clause parsing is token-position sensitive. Small lookahead or recovery changes can easily consume one token too many and corrupt parsing of later clauses or statements.
- Many parsers prepend clauses and then mutate only the newly added subchain. Incorrect list boundaries (`c != list`) would leak modifiers into previously parsed clauses.
- `cp_parser_omp_var_list_no_open` handles both ordinary identifiers and arbitrary lvalue locators. Changes to array-section normalization, `REFERENCE_REF_P` stripping, or component-reference continuation can affect later OpenMP semantic analysis.
- Tentative parsing paths for `depend`, `affinity`, `linear`, `allocate`, `uses_allocators`, `map`, and atomic expressions require balanced commit/abort behavior. Missing restoration of parser flags or scopes could cause cascading parse failures.
- OpenMP version compatibility diagnostics are embedded here, including deprecated `depend(source/sink)`, legacy `uses_allocators`, old `linear` modifier forms, `master` proc-bind affinity, `-` reductions, and unseparated map modifiers. Removing or moving these warnings can change user-facing diagnostics and fix-it hints.
- `cp_parser_omp_atomic` accepts many grammar variants and rewrites them into a small set of semantic forms. Its use of tree equality means apparently equivalent source forms can be rejected if their parsed trees differ.
- Loop-nest parsing mutates `parser->omp_for_parse_state` recursively and uses placeholder statements for later reassembly. Errors in depth/count accounting or placeholder ordering can miscompile collapsed loops, transformed loops, intervening code, or range-for loops.
- Range-for handling temporarily rewrites internal declaration names and decomposition value expressions, especially during template instantiation. This is fragile around scopes, lifetime extension, and nested range-for loops.
- Several clauses intentionally defer detailed validation to `finish_omp_clauses` or later semantic passes; this chunk may accept syntactically valid but semantically invalid trees.

## Unresolved Cross-Chunk References

- The chunk begins inside the previous Objective-C++ `@property` parser; the function header and earlier property-attribute handling are outside this range.
- `insert_structured_blocks` starts at line 49995 but its implementation continues after line 50000, so structured block insertion and the remaining OpenMP loop reassembly logic require the next chunk.
- `cp_parser_omp_unroll` and `cp_parser_omp_tile` are forward-declared in this chunk but defined elsewhere.
- The full construction and finalization of OpenMP loop constructs are only partially visible. Later code must consume the `omp_for_parse_state` vectors and placeholders populated by `cp_parser_omp_loop_nest`.
- Semantic meaning of the generated clause trees depends on `finish_omp_clauses`, `finish_omp_atomic`, `finish_omp_for`, mapper handling, array-section lowering, and OpenMP/OpenACC semantic checks outside this chunk.
- The exact directive masks passed to `cp_parser_oacc_all_clauses` and `cp_parser_omp_all_clauses` are defined by directive parsers outside this range.
