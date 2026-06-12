# Research: sources/gcc/gcc/fortran/trans-decl.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d370b1e4a72a_0001: lines 1-8003
- chunk_079852dbc0fb_0002: lines 8004-8648

## Synthesized Findings

### chunk_d370b1e4a72a_0001 lines 1-8003

# Chunk Research: chunk_d370b1e4a72a_0001

Source path: `sources/gcc/gcc/fortran/trans-decl.cc`  
Line range: 1-8003

## Scope

This chunk contains almost all of GCC Fortran's backend declaration and function setup implementation. It starts with file-level state for current function declarations, fake result variables, module generation, coarray registration, intrinsic/runtime function declarations, and saved local decl chains. It then implements symbol-to-`tree` declaration creation for labels, variables, procedure pointers, external and internal procedures, dummy argument lists, alternate entry thunks, function result temporaries, runtime library prototypes, deferred variable initialization, module variables, local declarations, OpenACC/OpenMP declaration metadata, main-program wrapper generation, return generation, and the beginning of CFI-to-gfortran descriptor conversion for BIND(C) dummies.

The chunk ends inside `gfc_conv_cfi_to_gfc`, just before the helper closes and before later function-code generation routines. The final cleanup tail of the CFI conversion helper and the main `gfc_generate_function_code` driver are outside this chunk.

## APIs And Entry Points

Externally visible or cross-file functions defined in this chunk include:

- `gfc_add_decl_to_function` appends a backend decl to `saved_function_decls` under `current_function_decl`.
- `gfc_build_label_decl`, `gfc_set_decl_location`, and `gfc_get_label_decl` create and cache backend `LABEL_DECL`s for Fortran labels, including OpenMP-region disambiguation.
- `gfc_set_decl_assembler_name` applies target assembler-name mangling.
- `gfc_can_put_var_on_stack` implements the `-fmax-stack-var-size` constant-size stack eligibility test.
- `gfc_finish_decl_attrs` marks scalar allocatable, pointer, and target variables in `DECL_LANG_SPECIFIC`.
- `gfc_allocate_lang_decl` allocates `struct lang_decl` storage for decls that need Fortran-specific flags.
- `gfc_get_module_backend_decl` resolves a module symbol against the global module symbol table and copies backend decls or derived-type declarations from prior module entries.
- `gfc_get_symbol_decl` is the central symbol-to-`VAR_DECL`/`PARM_DECL`/procedure decl API. It handles dummies, results, function symbols, use association, module variables, string lengths, arrays, coarrays, assign-statement auxiliaries, allocatable/finalizable/deferred initialization scheduling, and attributes.
- `gfc_shadow_sym` and `gfc_restore_sym` temporarily replace a symbol's backend decl and attributes.
- `gfc_get_extern_function_decl` creates or finds `FUNCTION_DECL`s for external, intrinsic, module, use-associated, and procedure-pointer calls.
- `gfc_create_function_decl` creates a procedure `FUNCTION_DECL`, alternate entry thunks, formal argument decls, OpenMP SIMD metadata, and declare-variant metadata.
- `gfc_get_fake_result_decl` creates or retrieves artificial local variables used for function return values, including alternate entry and mixed-entry-master result handling.
- `gfc_build_library_function_decl` and `gfc_build_library_function_decl_with_spec` create global runtime library function declarations, optionally with `fn spec` attributes.
- `gfc_build_builtin_function_decls` initializes file-scope `gfor_fndecl_*` runtime decl globals for STOP/ERROR STOP, runtime diagnostics, arguments/options, internal pack/unpack, coarrays, and intrinsic library helpers.
- `gfc_trans_vla_type_sizes` stabilizes VLA type-size and domain expressions before middle-end gimplification can move them too early.
- `gfc_init_default_dt` emits default initialization assignment for derived-type variables.
- `gfc_trans_deferred_vars` emits function entry/exit initialization and cleanup for deferred arrays, allocatables, pointers, character lengths, PDTs, finalizable derived types, assign-statement auxiliaries, class metadata, and OpenMP allocation attributes.
- `gfc_find_module` and `gfc_module_add_decl` maintain module debug-decl hash tables.
- `gfc_generate_module_vars` emits module variable, COMMON, namelist, coarray constructor, OpenMP declare-variant, USE statement debug, and parameter debug declarations.
- `gfc_add_caf_accessor` records coarray accessor registration expressions for later constructor emission.
- `gfc_generate_return` builds the current procedure's `RETURN_EXPR`.
- `finish_oacc_declare` rewrites OpenACC declare clauses into executable namespace code.

Important static helpers include:

- Symbol naming and mangling: `sym_identifier`, `gfc_sym_identifier`, `mangled_identifier`, `gfc_sym_mangled_identifier`, and `gfc_sym_mangled_function_id`.
- Variable finishing and scheduling: `gfc_finish_cray_pointee`, `gfc_finish_decl`, `gfc_finish_var_decl`, `decl_order`, `gfc_defer_symbol_init`, `gfc_create_string_length`, `gfc_add_assign_aux_vars`, and `add_attributes_to_decl`.
- Array and dummy argument construction: `create_index_var`, `gfc_build_qualified_array`, `gfc_build_dummy_array_decl`, and `create_function_arglist`.
- Function generation setup: `build_function_decl`, `trans_function_start`, `build_entry_thunks`, and `create_main_function`.
- Runtime decl initialization: `build_library_function_decl_1` and `gfc_build_intrinsic_function_decls`.
- Deferred initialization details: `gfc_trans_dummy_character`, `gfc_trans_auto_character_variable`, `gfc_trans_assign_aux_var`, `gfc_trans_vla_one_sizepos`, `gfc_trans_vla_type_sizes_1`, `gfc_init_default_pdt`, `init_intent_out_dt`, `gfc_null_and_pass_deferred_len`, and `get_proc_result`.
- Module/local generation: `generate_namelist_decl`, `gfc_create_module_variable`, `gfc_trans_use_stmts`, `check_constant_initializer`, `gfc_emit_parameter_debug_info`, `generate_coarray_sym_init`, `create_caf_accessor_register`, `generate_coarray_init`, `create_module_nml_decl`, `gfc_handle_omp_declare_variant`, `gfc_generate_contained_functions`, `generate_dependency_declarations`, `generate_local_decl`, `generate_local_nml_decl`, and `generate_local_vars`.
- Entry/main/diagnostic helpers: `gfc_trans_entry_master_switch`, `add_argument_checking`, `is_from_ieee_module`, `is_ieee_module_used`, `add_clause`, and `find_module_oacc_declare_clauses`.
- C interoperability conversion: the visible portion of `gfc_conv_cfi_to_gfc` converts a CFI descriptor into gfortran scalar or array descriptor state and starts building final copy-out/update code.

## Control Flow

Declaration creation is centered on `gfc_get_symbol_decl`. It first handles special dummy and result cases that already have backend declarations, including BIND(C) CFI descriptors, return-by-reference results, dummy arrays, dummy character lengths, and class/coarray array descriptors. If a symbol already has a backend decl, that decl is returned. Otherwise, use-associated module symbols are resolved through `gfc_get_module_backend_decl`; procedures are routed to local function declaration creation or external function declaration creation; normal variables get string-length decls first, then a `VAR_DECL`, then array descriptor metadata, deferred-init scheduling, static initializers, pointer/allocatable/class flags, ASSIGN auxiliaries, and OpenMP/OpenACC attributes.

Variable finalization is split. `gfc_finish_var_decl` applies storage class, public/private visibility, static vs automatic placement, volatile/asynchronous qualifiers, weak/TLS attributes, coarray static-storage decisions, and scalar lang-decl flags. `gfc_trans_deferred_vars` later emits executable initialization and cleanup in procedure bodies for the symbols queued in the namespace `tlink` chain by `gfc_defer_symbol_init`.

Dummy array handling chooses between using the incoming argument directly and creating a local descriptorless or packed copy. `gfc_build_dummy_array_decl` returns original dummies for pointer, allocatable, and assumed-rank arrays; otherwise it may create a local artificial `VAR_DECL`, record the saved incoming descriptor in `GFC_DECL_SAVED_DESCRIPTOR`, mark packed or partially packed status, and build bound/stride/offset variables via `gfc_build_qualified_array`.

Array qualification fills missing lbound, ubound, stride, offset, size, and coarray token fields. It chooses parent-function vs current-function declaration chains for contained procedures, creates CAF token variables for static coarrays under `-fcoarray=lib`, updates array type domains for incomplete descriptorless arrays, and constructs debug-friendly array `TYPE_DECL`s when bounds are variable.

Procedure declaration creation starts in `build_function_decl`, which creates a `FUNCTION_DECL`, determines public/static/external attributes, builds `RESULT_DECL`, applies pure/noinline/noreturn/weak attributes, and pushes the decl into the current or top-level binding. `create_function_arglist` then constructs visible arguments, hidden result arguments, hidden character-length arguments, optional VALUE presence flags, and coarray token/offset hidden arguments. For BIND(C) CFI descriptors it uses an underscore-prefixed incoming parameter name so later code can use the user-facing symbol name locally.

Alternate entry support creates an entry-master function and separate thunks. `build_entry_thunks` builds each thunk, forwards shared arguments and hidden string lengths to the master with a leading entry-id selector, synthesizes missing arguments as NULL or zero-length, and handles mixed entry-master result unions and BIND(C) character-return thunks.

Runtime library declaration setup is two-tiered. `gfc_build_builtin_function_decls` creates always-needed runtime decls and coarray decls when `flag_coarray == GFC_FCOARRAY_LIB`; it then calls `gfc_build_intrinsic_function_decls`, `gfc_build_intrinsic_lib_fndecls`, and `gfc_build_io_library_fndecls`. `gfc_build_intrinsic_function_decls` fills string, char4 string, character conversion, selected-kind, system-clock, power, shift, BLAS GEMM, stat/lstat/fstat, random-init, and CFI deep-copy helper decl globals.

Deferred variable translation is a large dispatcher over symbols in the procedure `tlink` chain. It handles implicit return variables, array-result biasing, deferred character result lengths, explicit class array results, PDT allocation/check/default initialization, INTENT(OUT) finalization and default initialization, unlimited-polymorphic vptr setup, static class allocatable initialization, explicit/assumed/deferred/assumed-rank array setup, allocatable/pointer scalar nullification and deallocation cleanup, character VLA declaration expressions, ASSIGN auxiliary initialization, and derived-type default initialization. It also patches `omp allocate` attributes after array allocation code has created the statement lists needed by later gimplification.

Module generation uses `gfc_generate_module_vars` as the public driver. It sets `module_namespace` and `cur_module`, emits COMMON blocks, traverses module symbols to create variables and namelists, optionally emits a static coarray constructor, processes OpenMP declare variants, clears `cur_module`, emits USE debug hooks, and emits debug-only decls for constants and unreferenced initialized variables.

Coarray static initialization under `-fcoarray=lib` is constructor-based. `generate_coarray_init` creates a synthetic static constructor function, calls `create_caf_accessor_register`, traverses namespace symbols through `generate_coarray_sym_init`, and finalizes the constructor through normal GCC function finalization. Each static nonallocatable referenced coarray registers with `gfor_fndecl_caf_register`, stores the returned data pointer back into the descriptorless array decl, and applies static initializer assignment or pointer-component nullification when needed.

Local declaration generation traverses namespace symbols through `generate_local_decl`. It forces referenced variable decl creation, emits warnings for unused dummy arguments, unused variables, unused parameters, unset function results, illegal WEAK on locals/dummies, and special BIND(C) character-by-value invariants. It also recursively declares symbols referenced only in array bounds or character length expressions to prevent missing dependency declarations.

`create_main_function` wraps the Fortran main program `MAIN__` in a C `main(int argc, char **argv)`. It emits coarray runtime initialization/finalization when needed, `_gfortran_set_args`, `_gfortran_set_options`, optional FPE/convert/record/subrecord runtime setup, calls the Fortran main, then returns zero.

The visible portion of `gfc_conv_cfi_to_gfc` starts by freeing allocatable INTENT(OUT) incoming CFI storage, emits `-fcheck=bounds` checks for CFI version, rank, attribute, base address, and type, initializes character length from `elem_len` when needed, maps scalar or array CFI base address into a gfortran descriptor, sets dtype/element length/type information for assumed-type dummies, computes rank, and handles required copy-in for noncontiguous CFI actual arguments passed to CONTIGUOUS or character len=* explicit/assumed-size dummies. It then builds gfortran descriptor bounds, strides, span, and offset, handles optional absent descriptors, and begins final copy-out/pointer-update logic.

## State And Side Effects

This chunk mutates GCC tree state, Fortran symbol state, and several file-level globals:

- `current_fake_result_decl` and `parent_fake_result_decl` cache artificial return storage, including entry-master result aliases.
- `saved_function_decls`, `saved_parent_function_decls`, and `saved_local_decls` accumulate decl chains to be installed into function/block `BIND_EXPR`s later.
- `module_namespace`, `cur_module`, `module_htab`, and per-module decl hash tables track the module currently being emitted and debug/import declarations for modules.
- `current_procedure_symbol` is read by `gfc_generate_return` and is set outside this chunk during function generation.
- `has_coarray_vars_or_accessors`, `caf_init_block`, and `caf_accessor_head` coordinate static coarray and remote-accessor registration constructor emission.
- `seen_ieee_symbol` is a traversal flag used by IEEE module detection.
- Numerous global `gfor_fndecl_*` variables are initialized with runtime library `FUNCTION_DECL`s and then used by expression, intrinsic, I/O, coarray, and statement translation code elsewhere.
- `gfc_static_ctors` is declared here as the static constructor list, though this chunk mainly creates constructor functions directly through the cgraph path.
- Symbol fields such as `backend_decl`, `attr.referenced`, `attr.access`, `attr.pointer`, `ts.u.cl->backend_decl`, `ts.u.cl->passed_length`, `tlink`, `mark`, and PDT/class metadata are mutated while declarations and initialization queues are built.
- Tree declaration flags are extensively set: `TREE_USED`, `TREE_STATIC`, `TREE_PUBLIC`, `DECL_EXTERNAL`, `DECL_CONTEXT`, `DECL_ARTIFICIAL`, `DECL_IGNORED_P`, `DECL_BY_REFERENCE`, `DECL_COMMON`, `DECL_INITIAL`, `DECL_NONLOCAL`, `TREE_ADDRESSABLE`, `TREE_READONLY`, `TREE_THIS_VOLATILE`, TLS model, visibility, OpenMP/OpenACC attributes, and Fortran lang-decl flags.
- Function generation manipulates global compiler context: `current_function_decl`, `input_location`, `cfun`, push/pop function contexts, push/pop binding levels, `rest_of_decl_compilation`, `make_decl_rtl`, `allocate_struct_function`, `dump_function`, and `cgraph_node::finalize_function`.
- Deferred initialization and CFI conversion build executable `tree` statements in `stmtblock_t`/`gfc_wrapped_block` init and cleanup lists, including runtime calls, loops, conditionals, descriptor writes, `malloc`, `free`, and `memcpy`.

## Dependencies

This chunk depends on GCC core tree, middle-end, and symbol-table APIs:

- Tree builders and mutators: `build_decl`, `build_function_type_vec`, `build_function_type_list`, `build_varargs_function_type_vec`, `build_pointer_type`, `build_reference_type`, `build_array_type`, `build_range_type`, `build_constructor`, `build_call_expr_loc`, `build_call_expr_loc_vec`, `fold_build*`, `fold_convert`, `build_fold_indirect_ref`, `build_fold_addr_expr_loc`, `tree_cons`, `chainon`, `pushdecl`, `pushdecl_top_level`, `layout_decl`, `layout_type`, and declaration/type macros.
- Function and cgraph APIs: `announce_function`, `rest_of_decl_compilation`, `make_decl_rtl`, `allocate_struct_function`, `push_function_context`, `pop_function_context`, `push_cfun`, `pop_cfun`, `dump_function`, `cgraph_node::create`, and `cgraph_node::finalize_function`.
- GCC attribute, debug, OpenMP/OpenACC, offload, and target hooks: `decl_attributes`, `targetm.mangle_decl_assembler_name`, `debug_hooks->imported_module_or_decl`, `debug_hooks->early_global_decl`, `oacc_replace_fn_attrib_attr`, `oacc_build_routine_dims`, `gfc_trans_omp_declare_simd`, `gfc_trans_omp_declare_variant`, `set_decl_tls_model`, `declare_weak`, and offload-var registration.

It depends heavily on Fortran front-end data structures and helpers:

- Symbols, namespaces, labels, expressions, constructors, namelists, USE statements, formal argument lists, entry lists, OpenMP namelists, OpenACC declare records, character lengths, array specs, PDT parameters, class components, and module/global symbol tables from `gfortran.h`.
- Type construction and descriptor helpers from `trans-types.h` and `trans-array.h`: `gfc_sym_type`, `gfc_get_function_type`, `gfc_typenode_for_spec`, `gfc_get_derived_type`, `gfc_get_union_type`, `gfc_get_nodesc_array_type`, `gfc_get_element_type`, descriptor field setters/getters, `GFC_TYPE_ARRAY_*`, `GFC_DESCRIPTOR_TYPE_P`, `GFC_ARRAY_TYPE_P`, and class descriptor accessors.
- Expression and statement translation helpers: `gfc_conv_expr`, `gfc_conv_initializer`, `gfc_conv_string_length`, `gfc_trans_assignment`, `gfc_trans_dummy_array_bias`, `gfc_trans_deferred_array`, `gfc_trans_auto_array_allocation`, `gfc_trans_static_array_pointer`, `gfc_trans_g77_array`, `gfc_trans_class_array`, `gfc_trans_array_cobounds`, `gfc_trans_array_bounds`, `gfc_add_init_cleanup`, `gfc_add_expr_to_block`, `gfc_add_modify`, and `gfc_simple_for_loop`.
- Runtime and semantic helpers: `gfc_return_by_reference`, `gfc_function_dependency`, `gfc_find_derived_vtab`, `gfc_find_vtab`, `gfc_get_symbol_decl`, `gfc_set_sym_referenced`, `gfc_is_finalizable`, `gfc_has_default_initializer`, PDT allocation/check/deallocation helpers, allocatable component finalization/nullification helpers, and coarray registration constants.
- Runtime library ABI names and signatures must match libgfortran. The comments for `set_options` explicitly require keeping the option array size and runtime implementation in sync.

## Risks And Edge Cases

- Symbol backend decl creation is highly order-sensitive. Character length variables, array bound variables, dummy descriptors, PDT parameter initialization, and result variables must be declared before dependent type sizes are gimplified or before deferred initialization emits code.
- `gfc_defer_symbol_init` builds a circular `tlink` chain with dependency ordering rules for dummies and old-style function result dependencies. Incorrect ordering can initialize bounds, lengths, or result-dependent variables too late.
- Static vs automatic placement is subtle. `gfc_finish_var_decl` can move large local variables to static storage based on `-fmax-stack-var-size`, then removes an `EXEC_INIT_ASSIGN` and turns it into a static initializer. This changes recursion/thread-safety and must avoid stealing unrelated init statements.
- Module and use-associated symbols share backend declarations through global module tables. Derived-type symbols, STRUCTURE/UNION cases, same-name generics, and submodule symbols require careful copying of type decls and string-length decls.
- BIND(C), ISO C binding, and CFI descriptors have special ABI behavior. The code relies on earlier front-end rewriting for character-by-value dummies, uses underscored PARM_DECLs for incoming CFI descriptors, and must convert descriptors both on entry and on exit.
- Dummy array repacking and descriptor copying are conditional on target attribute, `-frepack-arrays`, explicit bounds, assumed-size/shape/rank/deferred specs, class data components, and optional arguments. Returning the wrong descriptor for class arrays is explicitly called hazardous.
- Coarray support has multiple storage models. Under `-fcoarray=lib`, nonallocatable static coarrays need CAF token variables and constructor registration; lock/event types have special registration size/type handling; static initializers may be converted into runtime assignments after registration.
- Alternate entry support shares formal symbols across master and thunks, so thunks clear backend decls and character length backend decls after generation. Failing to reset these can reuse decls in the wrong function context.
- `current_function_decl`, `input_location`, `cfun`, and saved decl chains are mutable global state. Nested procedure generation, main wrapper generation, module constructors, and entry thunks must restore them correctly.
- OpenMP/OpenACC declaration attributes are attached early but may need later statement-list patching. `omp allocate` in particular stores references to init/cleanup statement lists and optional size locations after automatic array allocation has run.
- CFI copy-in/copy-out logic synthesizes nested loops over rank and element size using CFI `extent`, `sm`, and `elem_len`. Off-by-one rank handling, assumed-size `extent == -1`, noncontiguous stride detection, and character-kind element-length scaling are all correctness-sensitive.
- Several runtime checks are only emitted under `GFC_RTCHECK_BOUNDS`; without them malformed CFI descriptors can flow into descriptor conversion paths.
- The chunk uses many `gcc_assert` and `gcc_unreachable` guards for invariants established by earlier resolution. Front-end changes that relax or alter symbol states can turn these into compiler ICEs.

## Unresolved Cross-Chunk References

- `gfc_conv_cfi_to_gfc` continues beyond line 8003. The final code that writes CFI elem length and dimension metadata back on exit, wraps finalization for optional descriptors, and closes the helper is outside this chunk.
- `emit_not_set_warning` starts immediately after this chunk and likely connects return-value diagnostics with later function generation.
- `gfc_generate_function_code` is declared earlier but defined after this chunk. It is needed to see how `current_procedure_symbol`, `saved_function_decls`, `saved_local_decls`, `current_fake_result_decl`, `gfc_trans_deferred_vars`, local decl generation, contained function generation, return emission, and final function `BIND_EXPR` assembly are sequenced.
- Tail helpers after line 8003 also include constructor/block-data/saved-local-decl processing based on the top-level symbol map. Those are needed for full file-level behavior but are not part of this report.
- Many helpers called here are defined in other Fortran translation files, including array descriptor construction, expression conversion, derived-type finalization, PDT allocation, coarray statement lowering, OpenMP/OpenACC lowering, intrinsic library decl generation, and I/O library decl generation.


### chunk_079852dbc0fb_0002 lines 8004-8648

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

