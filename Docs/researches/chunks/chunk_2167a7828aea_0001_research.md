# Chunk Research: chunk_2167a7828aea_0001

Source path: `sources/gcc/gcc/fortran/openmp.cc`
Line range: 1-9477

## Scope

This chunk contains the first two thirds of GCC Fortran's OpenMP/OpenACC directive matcher and the beginning of directive clause resolution. It covers directive-name metadata, OpenMP/OpenACC clause parsing, construction of `gfc_omp_clauses` and namelists, declarative directive registration for declare mapper/reduction/target/variant/simd, metadirective parsing, `requires` tracking, atomic/cancel/end-directive matching, and the opening validation pass of `resolve_omp_clauses`.

The chunk ends inside `resolve_omp_clauses`, immediately after the `inscan` reduction checks and at the start of the duplicate/list-item cross-clause pass. Later semantic validation, directive-specific resolution, OpenACC block resolution, OpenMP block resolution, and UDR/UDM final resolution are outside this chunk.

## APIs And Entry Points

- `gfc_match_omp_eos` and `gfc_match_omp_eos_error` match directive termination, with special behavior while parsing context selector variants.
- Free helpers release OpenMP/OpenACC allocation graphs: `gfc_free_omp_clauses`, `gfc_free_oacc_declare_clauses`, `gfc_free_expr_list`, `gfc_free_omp_declare_simd(_list)`, `gfc_free_omp_declare_variant_list`, `gfc_free_omp_udr`, `gfc_free_omp_variants`, and `gfc_free_omp_udm`.
- Lookup helpers `gfc_find_omp_udr`, `gfc_find_omp_udm`, `gfc_omp_udr_find`, and `gfc_omp_udm_find` search namespace chains or symtrees for user-defined reductions and mappers, respecting interface-body boundaries.
- List and clause helper matchers include `gfc_match_omp_variable_list`, `gfc_match_omp_to_link`, `gfc_match_omp_detach`, `gfc_match_omp_doacross_sink`, `match_omp_oacc_expr_list`, `match_oacc_clause_gwv`, `gfc_match_oacc_clause_link`, `gfc_match_omp_map_clause`, `gfc_match_iterator`, `gfc_match_motion_var_list`, `gfc_match_omp_clause_reduction`, `gfc_omp_absent_contains_clause`, `omp_verify_merge_absent_contains`, `gfc_match_omp_clause_uses_allocators`, `gfc_match_omp_prefer_type`, `gfc_parser_omp_clause_init_modifiers`, `gfc_match_omp_init`, and duplicate-check helpers.
- `gfc_match_omp_clauses` is the central OpenMP/OpenACC clause parser. It receives an `omp_mask` of allowed clauses, fills `gfc_omp_clauses`, and performs parse-time duplicate, modifier, and syntax checks.
- OpenACC entry points covered here include `gfc_match_oacc_parallel(_loop)`, `gfc_match_oacc_kernels(_loop)`, `gfc_match_oacc_serial(_loop)`, `gfc_match_oacc_data`, `gfc_match_oacc_host_data`, `gfc_match_oacc_loop`, `gfc_match_oacc_declare`, `gfc_match_oacc_update`, `gfc_match_oacc_enter_data`, `gfc_match_oacc_exit_data`, `gfc_match_oacc_wait`, `gfc_match_oacc_cache`, `gfc_match_oacc_routine`, and `gfc_match_oacc_atomic`.
- OpenMP executable/directive entry points include `gfc_match_omp_allocate`, `gfc_match_omp_allocators`, `gfc_match_omp_assume`, `gfc_match_omp_assumes`, `gfc_match_omp_critical`, `gfc_match_omp_end_critical`, `gfc_match_omp_depobj`, `gfc_match_omp_dispatch`, loop/distribute/teams/target/parallel/task wrappers, `gfc_match_omp_error`, `gfc_match_omp_flush`, `gfc_match_omp_interop`, `gfc_match_omp_requires`, `gfc_match_omp_scan`, `gfc_match_omp_atomic`, `gfc_match_omp_barrier`, `gfc_match_omp_taskgroup`, `gfc_match_omp_cancel`, `gfc_match_omp_cancellation_point`, `gfc_match_omp_end_nowait`, and `gfc_match_omp_end_single`.
- Declarative and metadata matchers include `gfc_match_omp_declare_simd`, `gfc_match_omp_declare_mapper`, `gfc_match_omp_declare_reduction`, `gfc_match_omp_declare_target`, `gfc_match_omp_context_selector`, `gfc_match_omp_context_selector_specification`, `gfc_match_omp_declare_variant`, `gfc_match_omp_begin_metadirective`, `gfc_match_omp_metadirective`, `gfc_match_omp_groupprivate`, and `gfc_match_omp_threadprivate`.
- Resolution APIs visible in this chunk include helper checks `resolve_scalar_int_expr`, `resolve_positive_int_expr`, `resolve_nonnegative_int_expr`, data-clause pointer/array checks, `resolve_omp_udr_clause`, `is_predefined_allocator`, `gfc_resolve_omp_allocate`, `gfc_resolve_omp_assumptions`, and the beginning of `resolve_omp_clauses`.

## Control Flow

Directive matching is layered. Small wrappers select an execution opcode and an allowed-clause mask, then call either `match_acc` or `match_omp`, which delegates to `gfc_match_omp_clauses` and stores results in `new_st`. More complicated directives bypass the wrapper to validate directive-specific grammar or mutate namespace/symbol state immediately.

`gfc_match_omp_clauses` is a single loop over comma/space-separated clauses. It peeks the next character, dispatches through a large alphabetized `switch`, and only accepts clauses whose bit is present in the passed `omp_mask`. Successful clauses mutate scalar fields, boolean flags, expression pointers, or `c->lists[...]`. Many entries use `gfc_match_dupl_check` or sentinel values such as `OMP_MEMORDER_UNSET`, `OMP_AT_UNSET`, `OMP_DEVICE_TYPE_UNSET`, null expression pointers, and false booleans to reject duplicates.

Variable-list parsing is centralized in `gfc_match_omp_variable_list`. It can accept symbols, common blocks, array sections, derived-component refs, `omp_all_memory`, reverse insertion order, and an optional colon terminator. It appends a constructed `gfc_omp_namelist` chain to the requested list and restores `gfc_current_locus` plus frees partial nodes on syntax errors. `gfc_match_omp_to_link` is a related path for symbol/procedure/common-block lists used by declare-target style clauses.

Map-like clauses parse modifiers first, then variable lists. `map` supports `always`, `close`, `present`, and `mapper(id)` modifiers, maps type keywords to `gfc_omp_map_op`, rejects duplicate modifiers, attaches user-defined mappers when found, and defaults to the directive-provided map op when no map type is explicit. OpenACC copy/create/present/device/self/host clauses are normalized into `OMP_LIST_MAP` entries with map operations.

Reduction parsing handles OpenMP reduction modifiers (`inscan`, `task`, `default`), predefined operators, named intrinsic reductions, defined operator names, and user-defined reductions. If a target `in_reduction` is parsed, it also synthesizes a corresponding `OMP_LIST_MAP` `ALWAYS_TOFROM` item. User-defined reduction matching is speculative at parse time and depends on later type resolution.

Several clauses create nested or temporary namespaces. `gfc_match_iterator` builds block namespaces for iterator variables used in `affinity` and `depend`, storing range specifications as artificial array constructors. `gfc_match_omp_declare_mapper` and `gfc_match_omp_declare_reduction` create mapper/reduction namespaces containing artificial variables such as the mapper dummy, `omp_out`, `omp_in`, `omp_priv`, and `omp_orig`, then parse nested mapping or combiner/initializer expressions inside those namespaces.

OpenACC directive functions mostly use masks, but `gfc_match_oacc_declare`, `gfc_match_oacc_wait`, `gfc_match_oacc_cache`, and `gfc_match_oacc_routine` perform immediate semantic checks. They set symbol attributes for declare clauses, require update/cache operands, validate wait arguments, enforce cache-in-loop placement, detect routine parallelism conflicts, and record routine names in namespace state.

OpenMP declarative functions perform early state mutation. `gfc_match_omp_declare_target` validates list conflicts, updates symbol/common-block declare-target/link/local/device-type/indirect attributes, and frees temporary clauses. `gfc_match_omp_groupprivate` and `gfc_match_omp_threadprivate` set symbol/common-block attributes and, for groupprivate, imply declare-target local state with device type checks. `gfc_match_omp_requires` updates the program-unit `omp_requires` mask through `gfc_omp_requires_add_clause`.

Context selectors, declare variant, and metadirective parsing use OpenMP trait metadata from `omp-api.h`. Unknown selectors are accepted with warnings after ignoring extension properties. `match_omp_metadirective` parses `when`, `otherwise`, and deprecated `default` variants, temporarily sets `gfc_matching_omp_context_selector`, recursively calls `match_omp_directive`, and packages each variant as `gfc_omp_variant` code. For begin-metadirectives, variant directives must have an end directive.

The visible start of resolution validates scalar logical/integer expressions, schedule/order interactions, `depobj` type, object-vs-variable list items, OpenACC parameter special cases, and `inscan` reduction placement. It also initializes per-symbol mark fields before later duplicate and data-sharing checks that continue outside this chunk.

## State And Side Effects

- `new_st` is the parser output sink for most executable directives. Matchers set `new_st.op` and one of `new_st.ext.omp_clauses`, `new_st.ext.omp_namelist`, `new_st.ext.omp_name`, `new_st.ext.omp_bool`, or `new_st.ext.omp_variants`.
- `gfc_current_locus` is heavily saved/restored for backtracking and diagnostics. Many helpers use `old_loc`, `cur_loc`, or `saved_loc` to recover after failed speculative matches.
- `gfc_current_ns` is both read and temporarily replaced. Iterator, declare mapper, declare reduction, and context/variant paths create child namespaces and artificial symbols; failure paths must unlink or free them.
- Namespace fields mutated in this chunk include `omp_udr_root`, `omp_udm_root`, `omp_declare_simd`, `omp_declare_variant`, `omp_assumes`, `omp_requires`, `omp_target_seen`, `oacc_declare`, `oacc_routine_names`, and routine clause storage.
- Symbol/common-block attributes are set during matching for OpenACC declare/routine, OpenMP declare target, groupprivate/threadprivate, and declare allocate resolution. These include `oacc_declare_*`, `oacc_routine_*`, `omp_declare_target*`, `omp_groupprivate`, `threadprivate`, `omp_device_type`, `omp_declare_target_indirect`, and `omp_allocate`.
- Clause state is stored in `gfc_omp_clauses`: scalar expressions, lists by `OMP_LIST_*`, memory order, atomic op, default/defaultmap, schedule modifiers, OpenACC gang/worker/vector expressions, assumption records, interop strings, device type, fallback settings, and many booleans.
- Namelist nodes carry overloaded union state: map operations and mapper pointers, reduction op/UDR pointer, depend/doacross operation and iterator namespace, alignment/allocator expressions, linear metadata, present/read-only flags, interop type strings, common-block pointers, and adjustment-argument metadata.
- `gfc_error`, `gfc_error_now`, `gfc_warning`, `gfc_warning_now`, `inform`, `sorry_at`, and `gfc_buffer_error` are used directly; many matchers continue after issuing buffered diagnostics to report multiple errors.
- Memory ownership is manual. Clause/list/free helpers assume that expressions, strings, namespaces, namelists, UDR/UDM objects, and selector/property lists are explicitly freed or transferred into namespace-owned lists.

## Dependencies

- GCC Fortran parser and semantic infrastructure: `gfortran.h`, `match.h`, `parse.h`, `constructor.h`, `arith.h`, `diagnostic.h`, `target-memory.h`, `gfc_match_*`, `gfc_resolve_expr`, `gfc_get_*`, `gfc_free_*`, `gfc_add_*`, symbol attributes, namespaces, common blocks, loci, and expression constructors.
- OpenMP/OpenACC data types and enums from the Fortran front end: `gfc_omp_clauses`, `gfc_omp_namelist`, `gfc_omp_udr`, `gfc_omp_udm`, `gfc_omp_variant`, `gfc_omp_selector`, `gfc_omp_set_selector`, `gfc_omp_assumptions`, `gfc_omp_map_op`, `gfc_omp_list_type`, directive `EXEC_OMP_*`/`EXEC_OACC_*` opcodes, and `ST_OMP_*` statements.
- OpenMP runtime/API constants from `gomp-constants.h` and `omp-api.h`, including allocator values, interop foreign runtime ids, trait selector maps, and `omp_lookup_tss_code`/`omp_lookup_ts_code`.
- GCC utility infrastructure: `auto_vec`, `bitmap`, `pow2p_hwi`, `XNEWVEC`, `XCNEW`, `XRESIZEVEC`, `XALLOCAVEC`, `gfc_get_string`, `mpz_*`, and `gcc_assert`/`gcc_unreachable`.
- Later-file functions are referenced but not defined in this chunk, notably `match_omp_directive`, `is_omp_declarative_stmt`, `gfc_omp_end_stmt`, later `resolve_omp_clauses` logic, block/directive resolvers, context selector resolution, and final UDR/UDM resolution.

## Risks And Edge Cases

- `gfc_match_omp_clauses` is broad and stateful. New clauses must be placed so longer names win over substrings, duplicate sentinels are updated consistently, and parse failures restore `gfc_current_locus` before another clause alternative is tried.
- Several parser paths allocate before all syntax has been validated. Missing cleanup or incorrect transfer of ownership can leak expressions, namelists, namespaces, interop type strings, UDR/UDM nodes, or selector/property lists.
- Namespace switching is fragile. Iterator, mapper, reduction, and UDR expression parsing rely on restoring `gfc_current_ns` exactly; failed parses can otherwise leave artificial symbols visible in the wrong scope.
- Common blocks and individual common-block variables are treated differently across clauses. Declare target/groupprivate/allocate paths deliberately propagate attributes to common-block members and need duplicate/conflict checks to stay synchronized.
- User-defined reductions and mappers are only partially validated during parse. Type-specific matching, predefined-reduction conflicts, implicit procedure checks, and mapper applicability depend on later resolution.
- OpenMP version churn is encoded as warnings and special cases: deprecated `master`, `linear` old modifiers, `depend(source/sink)`, declare-target `to`, map modifiers without commas, and old `uses_allocators` forms; changing one version rule can affect many diagnostics.
- `omp_all_memory`, `omp_cur_iteration`, `iterator`, `source/sink`, and `doacross` parsing have tight restrictions by dependence type. Incorrect acceptance here would later produce namelists with null symbols or special op codes that general list processing may not expect.
- Atomic memory order defaults depend on enclosing program-unit `requires`. Mismatched `requires` timing or namespace selection can silently change default memory orders for later atomic constructs.
- The report range ends before duplicate symbol checks and most type/rank/attribute checks in `resolve_omp_clauses`, so parse-time acceptance does not imply semantic validity.

## Unresolved Cross-Chunk References

- `resolve_omp_clauses` continues after line 9477. The later duplicate-list checks, mapping/data-sharing validation, reduction resolution, allocator/use-device/interop checks, and directive-specific restrictions are not visible here.
- OpenMP loop/block resolution (`gfc_resolve_omp_do_blocks`, `resolve_omp_do`, nested-loop checks, target/dispatch resolution, and `gfc_resolve_omp_directive`) is outside this chunk and is needed to understand how parsed clauses affect final code semantics.
- OpenACC block/directive resolution (`gfc_resolve_oacc_blocks`, `gfc_resolve_oacc_declare`, `gfc_resolve_oacc_routines`, and `gfc_resolve_oacc_directive`) is outside this chunk.
- Final context-selector and metadirective resolution, including score expression validation and variant selection semantics, appears later.
- Final UDR/UDM resolution (`gfc_resolve_omp_udr`, `gfc_resolve_omp_udrs`, `gfc_resolve_omp_udm`, and `gfc_resolve_omp_udms`) is outside the chunk; this chunk only builds and partially resolves their parse-time namespaces.
- The directive dispatcher `match_omp_directive` is called from metadirective parsing but is not defined in this range, so the exact directive-name matching order for nested variants is a later-file dependency.
