# Research: sources/gcc/gcc/fortran/trans.cc

## Purpose
`trans.cc` provides shared lowering utilities and the top-level statement translation driver for gfortran. It manages temporary creation, statement-block/scoping mechanics, array-reference construction, runtime error and allocation helpers, finalization/deallocation logic for derived and class objects, and dispatch from resolved `gfc_code` nodes into specialized translators.

## Important APIs/Data Structures
- Translation globals: `gfc_msg_fault` and `is_assign_call`.
- Statement-block API around `stmtblock_t`: `gfc_start_block`, `gfc_init_block`, `gfc_merge_block_scope`, `gfc_finish_block`, `gfc_add_expr_to_block`, `gfc_prepend_expr_to_block`, `gfc_add_block_to_block`.
- Temporary/value helpers: `gfc_create_var`, `gfc_create_var_np`, `gfc_evaluate_now[_loc]`, `gfc_evaluate_data_ref_now`, `gfc_evaluate_now_function_scope`, `gfc_trans_force_lval`, `gfc_build_addr_expr`, `gfc_build_array_ref`, `gfc_build_spanned_array_ref`.
- Runtime/error helpers: `gfc_trans_runtime_error`, `gfc_trans_runtime_check`, `gfc_call_malloc`, `gfc_allocate_using_malloc`, `gfc_allocate_using_caf_lib`, `gfc_call_free`, `gfc_call_realloc`.
- Finalization/deallocation helpers: `gfc_add_comp_finalizer_call`, `gfc_add_finalizer_call`, `gfc_assignment_finalizer_call`, `gfc_finalize_tree_expr`, `gfc_deallocate_with_status`, `gfc_deallocate_scalar_with_status`.
- Translation entry points: `gfc_trans_code_cond`, `gfc_trans_code`, `gfc_generate_code`, `gfc_generate_module_code`, plus wrapped-block helpers `gfc_start_wrapped_block`, `gfc_add_init_cleanup`, `gfc_finish_wrapped_block`.

## Control Flow
- The local utility layer first turns frontend expressions into stable GCC trees. Non-constant values are captured into temporaries, pointer/address forms are normalized, and assignments are materialized with `MODIFY_EXPR`.
- Statement accumulation uses `stmtblock_t` as an opaque builder. `gfc_start_block` creates a scope with `pushlevel`, statements are appended/prepended, and `gfc_finish_block` emits either a simple statement list or a `BIND_EXPR` wrapping declarations plus body.
- `gfc_build_array_ref` centralizes array element access. It decides between direct `ARRAY_REF`, pointer arithmetic with span information, or scalar-coarray passthrough based on descriptor metadata and offset properties.
- Runtime diagnostics and allocation helpers synthesize library calls and conditional checks directly in tree form. The allocation path handles `malloc`, coarray registration, optional `STAT=`/`ERRMSG=`, and failure branches without routing through a separate runtime wrapper for every case.
- Finalization logic is layered. Helpers recover the final procedure pointer, element size, descriptor, and vptr/class data as needed, then emit conditional finalizer calls that respect allocatable/pointer state, optional presence, class indirection, and assignment-order rules from the Fortran standard.
- `trans_code` is the main dispatcher. It walks a linked `gfc_code` list, updates `input_location`, optionally emits labels, then switches on `code->op` to delegate to specialized lowering functions from `trans-stmt`, `trans-array`, `trans-io`, OpenMP/OpenACC handlers, and intrinsic-call helpers.
- Program-unit generation is thin here: `gfc_generate_code` routes block-data units separately and otherwise defers to function generation, while `gfc_generate_module_code` sets up a `NAMESPACE_DECL`, emits module variables, predeclares contained procedures for sibling calls, then lowers each contained procedure.

## Dependencies
- Depends on GCC tree/gimple helpers such as `create_tmp_var_raw`, `fold_build*`, `build_call_expr_loc`, binding-level APIs, and builtin declarations for `malloc`, `free`, `realloc`, and `__builtin_expect`.
- Uses many frontend services declared elsewhere: expression conversion, descriptor accessors, finalizability queries, class/vtab accessors, statement-specific translators, intrinsic translators, and module/declaration emitters.
- Integrates tightly with runtime decls declared in `trans.h`, especially `gfor_fndecl_runtime_*` and `gfor_fndecl_caf_*`.

## Integration Points
- This file is the connective tissue between semantic resolution and the specialized lowering files. Nearly every executable statement eventually passes through `trans_code`.
- Memory management and finalization helpers are reused by assignment, allocation, deallocation, class handling, and coarray lowering code across the frontend.
- `stmtblock_t` utilities define the common pattern other translation units use to stage pre/post/final code.
- Wrapped-block helpers provide structured cleanup emission for callers that need try/finally-like behavior.

## Risks
- Many helpers encode subtle Fortran semantics directly in tree-building code. Finalization order, optional-argument handling, allocatable status propagation, and coarray deregistration are easy places for standard conformance regressions.
- `trans_code` is a large switch over statement kinds; missing a new `EXEC_*` value or routing it through the wrong translator would usually fail late with `gfc_internal_error`.
- Array reference generation mixes descriptor metadata, span rules, and pointer arithmetic. A wrong branch can yield silently incorrect addressing rather than an immediate crash.
- Allocation/deallocation code has multiple runtime modes: plain heap, coarray library, OpenMP allocator interop, and unconditional cleanup. Divergence between these branches can create mode-specific bugs that basic tests miss.
- `is_assign_call` is global state used to suppress/adjust finalization behavior during assignment-call lowering; incorrect nesting or future reentrancy assumptions would be fragile.

## Test/Build Signals
- Build signal: the file is assertion-heavy (`gcc_assert`) and touches many shared declarations, so interface drift is usually caught during frontend compilation.
- Runtime signal: failures tend to appear in executable semantics tests for `ALLOCATE`/`DEALLOCATE`, derived-type finalization, class polymorphism, coarrays, ENTRY procedures, and statement lowering correctness.
- Coverage signal: valuable regression areas include assignment finalization ordering, optional arguments with VALUE, mixed ENTRY returns, span-based character/class array references, and coarray allocation/deallocation with `STAT=` and `ERRMSG=`.
