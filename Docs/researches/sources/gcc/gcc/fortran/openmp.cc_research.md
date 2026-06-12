# Research: sources/gcc/gcc/fortran/openmp.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2167a7828aea_0001: lines 1-9477
- chunk_94ee25b32e3f_0002: lines 9478-14024

## Synthesized Findings

### chunk_2167a7828aea_0001 lines 1-9477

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


### chunk_94ee25b32e3f_0002 lines 9478-14024

# Chunk Research: chunk_94ee25b32e3f_0002

Source path: `sources/gcc/gcc/fortran/openmp.cc`
Line range: 9478-14024

## Scope

This chunk covers the tail of GCC Fortran OpenMP/OpenACC semantic resolution in `openmp.cc`, starting inside `resolve_omp_clauses` and continuing to the end of the file. It validates clause list conflicts and clause-specific semantics, resolves OpenMP atomics, manages OpenMP/OpenACC region context while resolving nested blocks, validates loop canonical form and intervening code, resolves metadirectives and context selectors, maps internal `gfc_code` operations back to statement kinds, enforces OpenMP/OpenACC nesting restrictions, and resolves declare-simd, declare-variant, declare-reduction, and declare-mapper constructs.

The source file ends at line 14024, so this chunk contains the final implementation code in the file. The first function in this chunk, `resolve_omp_clauses`, begins before the chunk at line 9123; its initial setup, early scalar clause checks, and first part of duplicate-list initialization are cross-chunk context.

## Main APIs and Entry Points

- `resolve_omp_clauses(gfc_code *code, gfc_omp_clauses *omp_clauses, gfc_namespace *ns, bool openacc)` is continued from the previous chunk. This slice performs most clause list duplicate checks, clause item validation, allocator checks, map/data checks, reduction resolution, scalar expression checks, and OpenACC-specific validations.
- `resolve_omp_atomic(gfc_code *code)` validates and canonicalizes OpenMP/OpenACC atomic statement forms, including `READ`, `WRITE`, `UPDATE`, `CAPTURE`, `COMPARE`, and intrinsic MIN/MAX/IAND/IOR/IEOR forms.
- `gfc_resolve_omp_do_blocks(gfc_code *code, gfc_namespace *ns)` and `gfc_resolve_omp_parallel_blocks(gfc_code *code, gfc_namespace *ns)` set OpenMP context state, resolve nested blocks, and pre-check `inscan` scan placement.
- `gfc_omp_save_and_clear_state` and `gfc_omp_restore_state` save/restore this file's private OpenMP resolution state for callers that need isolated resolution.
- `gfc_resolve_do_iterator(gfc_code *code, gfc_symbol *sym, bool add_clause)` and `gfc_resolve_omp_local_vars(gfc_namespace *ns)` track predetermined-private loop iterators and optionally synthesize `PRIVATE` namelist entries.
- `resolve_omp_do(gfc_code *code)` validates OpenMP loop constructs, including canonical loop nest form, generated `TILE`/`UNROLL` loops, non-rectangular bounds, collapse depth, and intervening code.
- `gfc_resolve_omp_context_selector` and `resolve_omp_metadirective` resolve OpenMP context selector expressions and metadirective variants, pruning variants whose constant user conditions cannot match.
- `gfc_resolve_oacc_blocks`, `gfc_resolve_oacc_declare`, `gfc_resolve_oacc_routines`, and `gfc_resolve_oacc_directive` resolve OpenACC block contexts, declarations, routine names, and executable directives.
- `resolve_omp_target` and `resolve_omp_dispatch` enforce target-region nested-teams constraints and dispatch-following-call constraints.
- `gfc_resolve_omp_directive(gfc_code *code, gfc_namespace *ns)` is the main OpenMP executable directive resolver dispatching to the specialized helpers.
- `gfc_resolve_omp_declare(gfc_namespace *ns)` resolves `DECLARE SIMD` clauses, `DECLARE VARIANT` context selectors, and `adjust_args` lists.
- `gfc_resolve_omp_udrs(gfc_symtree *st)` and `gfc_resolve_omp_udms(gfc_symtree *st)` recursively resolve user-defined reductions and mappers via `gfc_resolve_omp_udr` and `gfc_resolve_omp_udm`.

## Clause Resolution

The chunk begins in the duplicate/conflict detection section of `resolve_omp_clauses`. It uses per-symbol marker bits (`mark`, `comp_mark`, `data_mark`, `dev_mark`, `gen_mark`, `reduc_mark`) to detect conflicts among list clauses. Component references are allowed to coexist more flexibly than whole-symbol entries; OpenACC gets an extra mixed component/non-component diagnostic.

Special duplicate and compatibility paths include:

- Device pointer/address clauses (`IS_DEVICE_PTR`, `HAS_DEVICE_ADDR`, `USE_DEVICE_PTR`, `USE_DEVICE_ADDR`) are tracked with `dev_mark` and `gen_mark`.
- Privatization and sharing clauses are separated from mapping/data clauses but checked later for illegal map/private combinations.
- Reduction-like clauses use `reduc_mark` so reductions can be diagnosed separately from generic/data/device conflicts.
- `FIRSTPRIVATE` and `LASTPRIVATE` are checked as the only adjacent exception pair, but each still conflicts with generic/device/data markers in several contexts.
- `ALIGNED` is reset and checked independently.
- `TO`/`FROM` clauses use `mark` to reject the same symbol appearing in both when no expression is attached.

Interop and dispatch clauses require scalar integer variables of `omp_interop_kind`, and non-`USE`/`INTEROP` action clauses must be definable. `DEPEND` on `INTEROP` requires an action clause with `targetsync`.

Allocator validation resolves `allocator` and `align` modifier expressions, enforces `omp_allocator_handle_kind` and positive power-of-two alignments, removes duplicate `allocate` list items with a warning, and ensures non-composite constructs list allocated variables in explicit privatization clauses. For `OMP ALLOCATE`/`ALLOCATORS` associated with a Fortran `ALLOCATE` statement, it cross-checks explicit and implicit list items, rejects coarrays, warns about deprecated executable `ALLOCATE`, and requires explicit allocator modifiers inside target regions unless `requires dynamic_allocators` applies.

The large per-list switch validates each clause category:

- `COPYIN`, `COPYPRIVATE`, `SHARED`, and `ALIGNED` enforce threadprivate, assumed-size, pointer intent, Cray pointer/pointee, associate-name, detach-handle, and alignment-expression constraints.
- `AFFINITY`, `DEPEND`, `MAP`, `TO`, `FROM`, and `CACHE` resolve iterator ranges, validate doacross/depend sink/depend object forms, resolve array sections, reject noncontiguous sections where required, enforce map item device-local restrictions, normalize target-enter/exit `TOFROM` map kinds, and validate OpenACC attach/detach operands.
- `IS_DEVICE_PTR` and `USE_DEVICE_PTR` rewrite deprecated non-`C_PTR` list items into `HAS_DEVICE_ADDR` or `USE_DEVICE_ADDR`, with warnings; `DISPATCH` rejects non-`TYPE(C_PTR)` `IS_DEVICE_PTR` items.
- `USES_ALLOCATORS` validates predefined memory spaces, allocator handle variables/predefined allocators, and one-dimensional named constant trait arrays of type `omp_alloctrait`.
- The default list handler covers reductions, linear clauses, private-like clauses, `USE_DEVICE`, and `DEVICE_RESIDENT`; it diagnoses threadprivate/Cray/associate-name misuse, assumed-size arrays, namelist variables, invalid pointer reductions, `DETACH` conflicts, target-private derived allocatable component limitations, reduction operator/type compatibility, user-defined reduction lookup and combiner/initializer resolution, linear-step constraints, and OpenACC device data restrictions.

After list validation, scalar clause expressions are resolved: `SAFELEN`, `SIMDLEN`, `NUM_TEAMS`, `DEVICE`, `FILTER`, `HINT`, `PRIORITY`, `DIST_SCHEDULE`, `THREAD_LIMIT`, `GRAINSIZE`, `NUM_TASKS`, OpenACC async/gang/worker/vector/wait expressions, `MESSAGE`, `SIZES`, and `DETACH`. It also checks incompatible clause pairs such as `GRAINSIZE` with `NUM_TASKS`, `REDUCTION` with `NOGROUP`, `FULL` with `PARTIAL`, `TILE` with `COLLAPSE`, and `DETACH` with `MERGEABLE`. OpenMP target data/enter/exit data constructs are required to contain suitable map/device clauses.

## Atomic Resolution

`expr_references_sym` recursively detects whether an expression references a symbol, excluding one expression node when needed. `is_conversion` recognizes intrinsic conversion functions and can accept narrowing and/or widening conversions. `is_scalar_intrinsic_expr` combines scalar/rank, coindex, intrinsic type, and optional variable/conversion checks.

`resolve_omp_atomic` first interprets the statement shape based on atomic clauses. It accepts compare-capture forms as an `IF` plus optional capture assignment, compare-only forms as a single guarded assignment, capture forms as two assignments in either order, and plain forms as one assignment. It emits targeted diagnostics for unexpected statements, missing `IF`, missing `ELSE`, or extra statements.

It then validates:

- Compare conditions use equality/equivalence and compare the updated scalar intrinsic variable against a scalar intrinsic expression.
- The update assignment writes a scalar intrinsic variable, reads a scalar intrinsic expression, and does not write an allocatable.
- `READ` reads from a scalar intrinsic variable; `WRITE` expressions do not reference the written variable.
- `CAPTURE` reads the same variable that the update writes.
- `COMPARE` uses the written variable as the first comparison operand, and the replacement expression is scalar and independent of the written variable.
- Update expressions are either binary operations in `var = var op expr` or `var = expr op var` form, or supported intrinsic calls. The code canonicalizes nested equivalent expressions and intrinsic argument order so the updated variable appears in the expected position.

The helper marks atomic capture assignments that do not reference the updated variable as swaps by OR-ing `GFC_OMP_ATOMIC_SWAP` into `atomic_op`.

## OpenMP Resolution State

The file-level state is:

- `omp_current_ctx`, a stack of `fortran_omp_context` frames containing the current `gfc_code`, sets of sharing clauses and private iterators, previous context, and an `is_openmp` flag.
- `omp_current_do_code`, the current outer loop for loop-associated directives.
- `omp_current_do_collapse`, the active collapse/ordered/sizes depth.

`gfc_resolve_omp_parallel_blocks` creates an OpenMP context, fills `sharing_clauses` from shared/private/reduction/linear-like lists, then resolves either loop-associated blocks through `gfc_resolve_omp_do_blocks` or ordinary nested blocks through `gfc_resolve_blocks`.

`gfc_resolve_omp_do_blocks` records the current DO and collapse depth, prevalidates `REDUCTION INSCAN` placement by finding the innermost collapsed body and ensuring it contains an `OMP SCAN` between two structured block sequences, then resolves the block and clears the current loop state.

`gfc_resolve_do_iterator` uses this state to avoid adding loop iterators already predetermined private by the innermost loop directive, ignores threadprivate symbols and symbols already in sharing clauses, and can prepend a synthesized `PRIVATE` namelist item to the current construct. `gfc_resolve_omp_local_vars` traverses namespace-local scalar integer/real variables and feeds them into this iterator tracking.

## Loop Canonicalization and Intervening Code

The loop helpers identify nested `EXEC_DO`, `EXEC_OMP_TILE`, and `EXEC_OMP_UNROLL` constructs through normal chains and block namespaces. `find_nested_loop_in_chain` and `find_nested_loop_in_block` perform simple discovery. `check_nested_loop_in_chain` and `check_nested_loop_in_block` additionally detect whether loop bounds or iteration symbols refer to variables bound inside intervening `EXEC_BLOCK`s.

Intervening-code validation uses `gfc_code_walker` through `icode_code_error_callback` and `icode_expr_error_callback`. It rejects loops, OpenMP executable directives, OpenMP runtime API calls, and already-diagnosed `CYCLE`/`EXIT` in intervening code, while permitting selected non-executable OpenMP directives such as `ASSUME` and `METADIRECTIVE`.

`restructure_intervening_code` rewrites imperfectly nested loop bodies by moving code before and after a nested loop into the innermost loop body. It wraps those statement sequences in synthetic `EXEC_BLOCK`s built by `make_structured_block`, with `ns->omp_structured_block = 1`, so later lowering can preserve structured-block information.

`resolve_omp_do` maps each loop directive op to a diagnostic name and SIMD status, resolves clauses, requires `SIZES` for `TILE`, computes collapse depth, and then validates each canonical loop level. It rejects `DO WHILE`, `DO CONCURRENT`, non-integer or threadprivate iterators, iterators on disallowed clauses, repeated outer iterators, iterators/bounds bound in intervening code, noncanonical start/end/step expressions, mismatched non-rectangular outer variables, insufficient nested loops, and invalid imperfect nesting under `ORDERED`, `REDUCTION INSCAN`, or `TILE`. It also handles generated loops from `TILE` and `UNROLL`, including `UNROLL PARTIAL` limits and unsupported generated-loop non-rectangular/imperfect cases.

## Metadirectives and Context Selectors

`gfc_resolve_omp_context_selector` resolves selector scores and property expressions. Scores must be scalar integer expressions and non-negative when constant. Device-number and boolean properties must have appropriate scalar types; in non-metadirective contexts they must also be constant. Invalid properties are replaced with safe constant expressions to prevent later ICEs. Constant false `user={condition(...)}` selectors can set `skip_p`, allowing `resolve_omp_metadirective` to prune variants that can never match.

`resolve_omp_metadirective` resolves each variant body, frees pruned variant selectors and nodes, and replaces a metadirective with its body when only a `nothing` variant remains.

## Directive Mapping and Nesting Restrictions

`omp_code_to_statement` and `oacc_code_to_statement` map executable `gfc_code` ops to parser statement enums for diagnostics. They cover the OpenMP and OpenACC directives resolved by this file and `gcc_unreachable` on unsupported ops.

`resolve_oacc_directive_inside_omp_region` rejects OpenACC directives nested inside active OpenMP regions. `resolve_omp_directive_inside_oacc_region` performs the reverse check for OpenMP inside OpenACC regions. Both use `omp_current_ctx` and the mapping helpers to report human-readable directive names.

## OpenACC Resolution

`resolve_oacc_nested_loops` validates collapsed/tiled OpenACC loop nests. It rejects `DO WHILE`, `DO CONCURRENT`, non-integer iteration variables, non-rectangular collapsed/tiled iteration spaces, imperfect nesting with executable statements between loops, and insufficient loop depth.

`resolve_oacc_loop_blocks` handles OpenACC tiled-loop block preprocessing: it rejects simultaneous gang/worker/vector parallelization of tiled loops, converts `*` tile factors represented as null expressions into integer zero constants, and requires explicit tile factors to be positive constant integer expressions.

`gfc_resolve_oacc_blocks` creates an OpenACC context, records private clause symbols as sharing-clause exclusions for iterator handling, resolves nested blocks, and restores the previous context. `resolve_oacc_loop` resolves OpenACC clauses with `openacc=true`, then validates either tiled or collapsed loop depth. `gfc_resolve_oacc_declare` validates OpenACC declare clause items, rejects array sections, warns for ignored parameters except device-resident cases, checks duplicate appearances, and validates device-resident arrays. `gfc_resolve_oacc_routines` ensures routine names refer to procedures and marks them declare-target. `gfc_resolve_oacc_directive` is the executable OpenACC dispatch entry point and also delegates OpenACC atomic resolution to `resolve_omp_atomic`.

## OpenMP Directive Dispatch

`resolve_omp_target` enforces that a target region containing a nested teams construct contains no other statement, declaration, or directive outside that single teams construct. It handles an initial block wrapper and a metadirective first statement whose selected variants may contain teams constructs.

`resolve_omp_dispatch` requires an `OMP DISPATCH` directive to be followed by a call or assignment from a function call, and rejects procedure pointers.

`gfc_resolve_omp_directive` is the central OpenMP executable resolver. It rejects OpenMP-in-OpenACC nesting, initializes exception handling for non-atomic directives, dispatches loop-like ops to `resolve_omp_do`, resolves ordinary clause-bearing directives through `resolve_omp_clauses`, adds target-update `TO`/`FROM` requirements, validates atomic clauses and body shape, enforces named `CRITICAL` for nonzero hints, checks `SCAN` placement via the temporary `if_present` flag, resolves dispatch, and resolves metadirectives.

## Declare Constructs, Reductions, and Mappers

`gfc_resolve_omp_declare` resolves namespace-level declarative constructs. For `DECLARE SIMD`, it verifies an explicit procedure name refers to the containing procedure and resolves its clauses. For `DECLARE VARIANT`, it resolves context selectors and validates `adjust_args` entries, including range forms and `omp_num_args` offsets. Entries must be dummy parameter variables or positive integer constants unless they are already flagged erroneous or are range/offset expressions.

`omp_udr_callback` is used by `gfc_resolve_omp_udr` to walk declare-reduction combiner and initializer expressions. It ensures combiners reference only `OMP_OUT`/`OMP_IN`, and initializers reference only `OMP_PRIV`/`OMP_ORIG`.

`gfc_resolve_omp_udr` validates reduction operators, rejects predefined reduction redefinitions, requires constant character length, walks combiner/initializer bodies, rejects alternate returns in combiner/initializer subroutine calls, requires initializer calls to pass `OMP_PRIV`, and requires an initializer for derived types without default initialization.

`gfc_resolve_omp_udrs` recursively walks symtrees and resolves every UDR in each node's list. `gfc_resolve_omp_udm` resolves mapper clauses and requires at least one `MAP` clause to map the mapper variable or an element of it. `gfc_resolve_omp_udms` recursively resolves mapper lists in symtrees.

## Dependencies

This chunk depends heavily on GCC Fortran front-end infrastructure:

- Core AST and semantic types: `gfc_code`, `gfc_expr`, `gfc_symbol`, `gfc_namespace`, `gfc_omp_clauses`, `gfc_omp_namelist`, `gfc_ref`, `gfc_array_ref`, `gfc_actual_arglist`, `gfc_symtree`, `gfc_omp_udr`, `gfc_omp_udm`, and OpenMP/OpenACC enum families.
- Resolution and traversal helpers: `gfc_resolve_expr`, `gfc_resolve_code`, `gfc_resolve_blocks`, `gfc_code_walker`, `gfc_traverse_ns`, `gfc_find_sym_in_expr`, `gfc_expr_attr`, `gfc_is_simply_contiguous`, `gfc_is_not_contiguous`, `gfc_compare_types`, `gfc_convert_type`, and `gfc_typename`.
- Allocation/free helpers: `gfc_get_code`, `gfc_get_omp_namelist`, `gfc_free_omp_namelist`, `gfc_get_constant_expr`, `gfc_get_int_expr`, `gfc_get_logical_expr`, `gfc_free_expr`, and selector/free helpers defined earlier in the file.
- OpenMP-specific helpers from earlier code: `gfc_find_omp_udr`, `resolve_omp_udr_clause`, `gfc_omp_udr_predef`, `gfc_resolve_omp_allocate`, `gfc_resolve_omp_assumptions`, `omp_runtime_api_procname`, `gfc_add_omp_declare_target`, `oacc_is_loop`, `resolve_oacc_data_clauses`, `resolve_oacc_deviceptr_clause`, and scalar integer clause resolvers.
- GCC utility infrastructure: `hash_set`, `gcc_assert`, `gcc_unreachable`, `gcc_fallthrough`, `mpz_*`, `HOST_WIDE_INT`, `pow2p_hwi`, diagnostics (`gfc_error`, `gfc_warning`, `sorry_at`, `gfc_error_now`), and options such as `OPT_Wopenmp`, `OPT_Wdeprecated_openmp`, and `OPT_Wsurprising`.

## State and Side Effects

- Clause resolution mutates `gfc_omp_clauses` lists, especially by removing duplicate `ALLOCATE` entries and moving deprecated non-`C_PTR` `IS_DEVICE_PTR`/`USE_DEVICE_PTR` entries into address clauses.
- Clause resolution marks symbols through transient marker fields and resets only some of them locally; correctness depends on the mark discipline established before the chunk.
- Reduction resolution can mutate namelist entries from predefined operators to `OMP_REDUCTION_USER`, attach resolved UDR combiner/initializer code, and clear invalid UDR references.
- Atomic resolution can rewrite expression trees into canonical forms, reorder intrinsic argument lists, insert conversions, and set the `GFC_OMP_ATOMIC_SWAP` bit.
- Loop resolution can restructure the AST for imperfectly nested collapsed loops by moving intervening code into synthetic structured blocks.
- Context management uses file-static mutable state and stack-allocated context frames; save/restore APIs are required when callers resolve code outside the normal recursive flow.
- Metadirective resolution can delete variants and replace an entire metadirective node with its inner body.
- OpenACC tile preprocessing materializes integer zero expressions for wildcard tile entries.

## Risks and Edge Cases

- The chunk begins mid-function, so any analysis of marker initialization, early clause checks, or parameter defaults must include the previous chunk around `resolve_omp_clauses` lines 9123-9477.
- Symbol marker fields are reused across many unrelated checks. Missing a reset or adding a new clause category without updating all marker passes could cause false duplicate diagnostics or missed conflicts.
- Several paths deliberately mutate clause lists while iterating. The `ALLOCATE`, `IS_DEVICE_PTR`, `USE_DEVICE_PTR`, and OpenMP 5.1 `USE_DEVICE_PTR` migration code all need careful `prev`/`next` handling to avoid losing nodes.
- `resolve_omp_atomic` assumes earlier resolution left a constrained AST shape; malformed trees can hit assertions or rely on "already diagnosed" comments. Its canonicalization rewrites expression pointers in place and must preserve type correctness.
- Loop restructuring changes statement ownership and block namespace layout. It depends on finding a nested loop and on later lowering honoring `omp_structured_block`.
- `check_nested_loop_in_block_state` is a static temporary used by namespace traversal. It is not reentrant; nested traversal would need the same single-threaded front-end assumption.
- OpenMP/OpenACC nesting diagnostics rely on `omp_current_ctx`; directives resolved outside the normal block-context entry points may miss or misreport nesting violations.
- Metadirective pruning assumes an `otherwise` variant remains unless errors occurred. If parser invariants change, the replacement path could dereference an absent variant list.
- Several diagnostics cite specification-version behavior, deprecations, or "not yet supported" cases. Future OpenMP/OpenACC changes may require revisiting accepted clauses and generated-loop support.

## Unresolved Cross-Chunk References

- The signature and first half of `resolve_omp_clauses` are outside this chunk. That earlier code defines local variables such as `list`, `n`, `el`, `linear_op`, performs initial scalar/schedule/depend checks, and initializes the symbol markers this chunk relies on.
- Clause parsing and construction are earlier in the file, especially `gfc_match_omp_clauses`, list constructors, map/reduction parsing, OpenACC matchers, `DECLARE VARIANT`, `DECLARE REDUCTION`, and `DECLARE MAPPER` matchers.
- Helper definitions used here but defined before the chunk include `oacc_is_loop`, scalar expression resolvers, `resolve_oacc_data_clauses`, `resolve_oacc_deviceptr_clause`, `resolve_omp_udr_clause`, `gfc_find_omp_udr`, `gfc_omp_udr_predef`, and `gfc_resolve_omp_assumptions`.
- Type definitions and enum values for `gfc_code`, `gfc_omp_clauses`, `gfc_omp_namelist`, `EXEC_OMP_*`, `EXEC_OACC_*`, `OMP_LIST_*`, `OMP_MAP_*`, memory-order values, and trait selector maps are declared in headers or other source files.
- Later lowering and code generation are outside this file. The report can identify AST mutations such as structured-block wrapping, atomic canonicalization, and clause-list rewrites, but not how `omp-low.cc` or Fortran trans code ultimately lowers them.

