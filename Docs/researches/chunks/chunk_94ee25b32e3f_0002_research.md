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
