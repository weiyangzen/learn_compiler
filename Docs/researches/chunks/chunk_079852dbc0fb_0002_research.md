# Chunk Research: chunk_079852dbc0fb_0002

Source path: `sources/gcc/gcc/fortran/trans-decl.cc`
Line range: 8004-8648

## Scope

This chunk covers the tail of a CFI descriptor copy-back helper, the warning helper `emit_not_set_warning`, the full procedure lowering entry point `gfc_generate_function_code`, disabled static-constructor emission scaffolding, BLOCK DATA lowering, saved-local-declaration helpers, BLOCK construct local processing, and the final generated GTY include.

The first visible lines start inside a function whose signature is outside the requested range. From nearby context, this tail handles copy-out/finalization from GCC Fortran descriptors back into CFI descriptors for `BIND(C)` dummy arguments.

## APIs

- Partial enclosing CFI finalization helper, lines 8004-8060: updates CFI `elem_len`, per-dimension lower bound, extent, and stride multiplier from a GFC descriptor, guarded by optional-argument presence when needed. The function name and setup are outside this chunk.
- `emit_not_set_warning(gfc_symbol *sym)`: emits `-Wreturn-type` for unset function results when the symbol is its own result, and suppresses later warnings on the backend decl when return-type warnings are enabled.
- `gfc_generate_function_code(gfc_namespace *ns)`: main Fortran procedure code-generation routine. It creates or reuses the function decl, lowers COMMON blocks, CFI/BIND(C) argument bridges, contained functions, local variables, coarray initialization, recursion checks, IEEE FP-state save/restore, executable code, result initialization/return handling, deferred-variable cleanup, GENERIC body wrapping, cgraph registration/finalization, use-statement translation, parameter debug info, and main-program wrapper generation.
- `gfc_generate_constructors(void)`: currently asserts `gfc_static_ctors == NULL_TREE`; all historical constructor-emission logic is compiled out under `#if 0`.
- `check_block_data_decls(gfc_symbol *sym)`: namespace traversal callback that warns when a non-artificial variable in BLOCK DATA is not in COMMON and `warn_unused_variable` is enabled.
- `gfc_generate_block_data(gfc_namespace *ns)`: lowers a BLOCK DATA unit by setting source location, translating COMMON/DATA state, warning for non-COMMON local variables, and emitting a public static dummy variable to force duplicate-name linker errors.
- `gfc_start_saved_local_decls()` / `gfc_stop_saved_local_decls()`: bracket local declaration collection for block-like scopes. The stop routine reverses `saved_local_decls`, pushes each decl into the current binding level, and clears the list.
- `gfc_process_block_locals(gfc_namespace *ns)`: processes local variables for a Fortran `BLOCK` construct, including coarray initialization when needed.
- `#include "gt-fortran-trans-decl.h"`: generated GCC garbage-collection metadata include for GTY roots and types in this translation unit.

## Control Flow

The descriptor finalization tail first exits early for non-arrays after character length update. For arrays, it builds a loop from `idx = 0` to `rank - 1`, assigning `cfi->dim[idx].lower_bound` from GFC descriptor lbound, `extent` from ubound minus lbound plus one, and `sm` from GFC stride multiplied by descriptor span. That loop is wrapped in a conditional that only runs when the CFI descriptor base address is non-null. Optional arguments wrap the entire finalization block in `if (cfi_desc != NULL)`.

`gfc_generate_function_code` begins by saving `current_procedure_symbol`, assigning `sym->tlink = sym`, creating a missing backend function declaration, and handling nested-function context by pushing a function context and isolating `saved_function_decls`. It starts frontend/backend function state through `trans_function_start`, initializes statement blocks, and synchronizes character length declarations across entry-point result symbols.

The next phase lowers non-executable procedure setup. It translates COMMON blocks, resets parent fake-result state for module/external procedures, and for `BIND(C)` dummy arguments that are CFI descriptors either schedules direct CFI-to-GFC conversion for unreferenced dummies or creates a local GFC descriptor/pointer variable for referenced dummies. Character length backend decls may be created or evaluated; `fsym->backend_decl` is temporarily nulled so `gfc_sym_type` returns the GFC-side type rather than the CFI parameter type. Array descriptors may be stack-allocated with `BUILT_IN_ALLOCA`; optional locals get language decl metadata.

The procedure then processes OpenMP declare-variant interfaces, contained functions, local vars, and library-coarray initialization. It restores the correct fake-result-decl handle for module/external procedures, emits optional runtime recursion checks for non-recursive procedures, and saves IEEE floating-point state if an IEEE module is used.

Body generation initializes alternate-return values for subroutines with non-void result slots, emits entry-master dispatch when entries exist, optionally inserts dummy argument bounds checking, finishes OpenACC declare handling, translates `ns->code` while temporarily installing `gfc_current_ns` if needed, and appends the translated code to the body block.

Function-result handling then ensures special parameterized derived type results can be materialized, initializes result storage for allocatable scalar results, allocatable class data, derived-type default initializers, and derived results with allocatable components. Missing or artificial result decls trigger `emit_not_set_warning`. When a result exists, an explicit `gfc_generate_return()` is appended.

Cleanup generation resets the recursion-check static variable and restores IEEE FP state. The body is wrapped with `gfc_start_wrapped_block`; `gfc_trans_deferred_vars` adds allocation/deallocation handling for deferred locals, then `gfc_add_init_cleanup` installs generated init and cleanup blocks. Saved function decls are pushed into the binding level, the final `BIND_EXPR` is built around current decls and the saved tree, the original GENERIC dump is emitted, `cfun` is cleared, nested function context is popped if needed, and the function is registered or finalized in cgraph. Final side effects translate use statements, emit parameter debug info, create the C `main` wrapper for a main program, and restore `current_procedure_symbol`.

`gfc_generate_block_data` is linear: set `input_location`, call `gfc_trans_common`, traverse the namespace with `check_block_data_decls`, choose a mangled block-data identifier or `__BLOCK_DATA__`, build a public static ignored `VAR_DECL`, push it, and hand it to `rest_of_decl_compilation`.

`gfc_process_block_locals` brackets `generate_local_vars(ns)` with saved-local-decl start/stop and mirrors the procedure-level coarray initialization test.

## State Mutations

- Current procedure/function state: `current_procedure_symbol`, `current_function_decl`, `cfun`, `gfc_current_locus`, `gfc_current_ns`, and nested function context stacks.
- Function declaration state: `sym->backend_decl`, `DECL_SAVED_TREE(fndecl)`, `DECL_INITIAL(fndecl)`, `BLOCK_SUPERCONTEXT`, `DECL_RESULT`, binding-level decls from `getdecls()`, and cgraph node/finalization state.
- Saved decl lists: `saved_function_decls`, `saved_parent_function_decls`, and `saved_local_decls` are reversed, pushed, cleared, or restored depending on nesting.
- Fake-result state: `parent_fake_result_decl` and `current_fake_result_decl` are reset/restored around module and external procedure generation; result creation uses `gfc_get_fake_result_decl` when needed.
- BIND(C) dummy state: referenced CFI dummies can have `fsym->backend_decl` replaced by a newly pushed local descriptor pointer, while the original CFI parameter is retained through `gfc_conv_cfi_to_gfc` and related saved-descriptor metadata.
- Statement blocks: `init`, `cleanup`, `outer_block`, `body`, `try_block`, descriptor-finalization `block`/`block2`/`loop_body`, and BLOCK DATA/local-decl generated statements are populated with GCC tree expressions.
- Runtime-check state: a static local `recurcheckvar` is created and initialized false, checked/set true on entry, then reset false in cleanup.
- IEEE state: `fpstate` captures the result of `gfc_save_fp_state` and is consumed by `gfc_restore_fp_state`.
- Coarray state: `has_coarray_vars_or_accessors` is set from `caf_accessor_head != NULL`, and `generate_coarray_init` may consume accessor/static coarray data when `flag_coarray == GFC_FCOARRAY_LIB`.
- BLOCK DATA state: `input_location` is assigned from the block-data procedure or current locus, and a public static ignored global variable is emitted for uniqueness.

## Dependencies

This chunk depends heavily on earlier helpers in `trans-decl.cc`, including function declaration creation/startup, fake result lookup, local/module variable generation, coarray initialization, entry-master dispatch, argument checking, deferred-variable handling, main wrapper generation, and CFI conversion helpers. Visible references include `gfc_create_function_decl`, `trans_function_start`, `gfc_trans_common`, `gfc_generate_contained_functions`, `generate_local_vars`, `generate_coarray_init`, `gfc_get_fake_result_decl`, `get_proc_result`, `gfc_trans_deferred_vars`, and `create_main_function`.

It also depends on Fortran frontend semantic data structures: `gfc_namespace`, `gfc_symbol`, `gfc_formal_arglist`, `gfc_entry_list`, `gfc_expr`, symbol attributes (`is_bind_c`, `optional`, `dimension`, `allocatable`, `pointer`, `subroutine`, `function`, `entry_master`, `recursive`, `is_main_program`, etc.), type specs (`BT_CHARACTER`, `BT_DERIVED`, `BT_CLASS`), derived/class component flags, array specs, and namespace entries/code.

Tree/GCC backend dependencies include `tree`, `VAR_DECL`, `FUNCTION_DECL`, `RESULT_DECL`, `BIND_EXPR`, `COND_EXPR`, `DECL_*` and `TREE_*` macros, `fold_build*_loc`, `build_decl`, `build_call_expr_loc`, `pushdecl`, `poplevel`, `dump_function`, `set_cfun`, `cgraph_node`, builtins such as `BUILT_IN_ALLOCA`, and generated GC support from `gt-fortran-trans-decl.h`.

External frontend/subsystem dependencies include OpenMP declare-variant lowering (`flag_openmp`, `gfc_handle_omp_declare_variant`), OpenACC declare handling (`finish_oacc_declare`), runtime-check options (`gfc_option.rtcheck`), coarray mode (`flag_coarray`), IEEE module detection/save/restore, diagnostics (`gfc_warning`, `suppress_warning`), debug info traversal (`gfc_emit_parameter_debug_info`), and use-statement translation.

Known callers visible by repository search include `gfc_generate_module_vars` calling `gfc_generate_function_code` for contained module procedures, `trans-stmt.cc` calling `gfc_process_block_locals` for BLOCK constructs, and OpenMP/block-association paths bracketing saved local decls through `gfc_start_saved_local_decls` and `gfc_stop_saved_local_decls`.

## Risks And Edge Cases

- The chunk begins in the middle of descriptor finalization, so correctness of `rank`, `size_var`, `do_copy_inout`, `cfi`, `cfi_desc`, `gfc_desc`, and initialized statement blocks depends on preceding lines.
- Optional CFI descriptor finalization checks only `cfi_desc != NULL`; any mismatch between the CFI descriptor pointer and the saved local descriptor pointer would leave copy-back state inconsistent.
- Array CFI dimension copy-back runs only when `cfi->base_addr != NULL`. This avoids writing dimension fields for absent/unallocated cases, but callers relying on dimension metadata for null-base descriptors would not receive updates.
- The BIND(C) path temporarily clears `fsym->backend_decl` to query the GFC-side type, then replaces it with `desc_p`. Any early exit between those operations would corrupt symbol state; the visible code has no such early exit after the nulling.
- Stack allocation of local descriptors with `BUILT_IN_ALLOCA` assumes the computed descriptor type and size are correct and that the lifetime only needs to cover the generated function body.
- `saved_function_decls` and `saved_parent_function_decls` are global lists with manual save/restore around nested function generation. Missing restoration would leak decls across procedures or nest them under the wrong function.
- Recursion checking uses one static logical variable per generated function. Cleanup must run on every normal exit path that passes through the generated cleanup; abnormal exits or later transformations must preserve the cleanup edge.
- Result initialization distinguishes many cases by attributes on both `sym` and `sym->result`. Gaps here can produce either false unset-result warnings or uninitialized allocatable/pointer components.
- `emit_not_set_warning` suppresses warnings on `sym->backend_decl` whenever return-type warnings are enabled, even when it did not emit the specific warning because `sym != sym->result`.
- `gfc_generate_constructors` currently asserts that `gfc_static_ctors` is null while retaining disabled legacy emission code. Any future producer of `gfc_static_ctors` would trip this assertion unless constructor generation is restored or redesigned.
- BLOCK DATA uniqueness relies on emitting a public static symbol with the mangled block-data name. The visible comment has a typo ("mane"), but behavior is to force duplicate linker diagnostics.
- `gfc_start_saved_local_decls` only asserts `current_function_decl != NULL_TREE`; nested or mismatched start/stop calls would overwrite `saved_local_decls` and lose queued declarations.
- `gfc_process_block_locals` reuses the global `has_coarray_vars_or_accessors`; interleaving with outer procedure generation would require the surrounding code to respect this shared flag.

## Unresolved Cross-Chunk References

- The descriptor finalization helper's function name, parameters, early exits, and copy-in/copy-out setup are before line 8004.
- Definitions of `gfc_conv_cfi_to_gfc`, `is_CFI_desc`, descriptor field helpers, and CFI/GFC descriptor layout macros are outside this chunk and determine the exact ABI contract.
- `trans_function_start`, `gfc_create_function_decl`, `gfc_trans_deferred_vars`, `generate_local_vars`, `generate_coarray_init`, and fake-result management are implemented earlier and are required to validate declaration ordering and cleanup semantics.
- Entry point handling through `gfc_trans_entry_master_switch` and character result length sharing depends on entry-list construction outside this range.
- Result initialization helpers such as `gfc_generate_initializer`, `gfc_trans_structure_assign`, `gfc_nullify_alloc_comp`, `gfc_reset_vptr`, and `gfc_generate_return` are external to this chunk.
- The exact pairing of `gfc_start_saved_local_decls` / `gfc_stop_saved_local_decls` in statement translation is outside this file range; visible callers in `trans-stmt.cc` need to preserve nesting invariants.
- Contents of generated `gt-fortran-trans-decl.h` are not visible here, so this chunk can only identify the dependency on GCC GC metadata, not the generated roots/marking code.
