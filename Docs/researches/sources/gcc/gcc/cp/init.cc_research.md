# Research: sources/gcc/gcc/cp/init.cc

## Purpose
`sources/gcc/gcc/cp/init.cc` is GCC C++ front-end's main implementation file for object initialization and teardown semantics. It covers zero/value initialization, constructor member/base initialization ordering, vtable pointer setup, array element construction, `new` expression lowering, `delete` expression lowering, and destructor cleanup scheduling. In practice, this file is where high-level C++ initialization rules are turned into GCC `tree` IR fragments and statement expressions that the later middle end can lower further.

## Important APIs/Data Structures
- `tree`: the dominant IR node type for types, declarations, expressions, constructors, statement expressions, and helper temporaries.
- `vec<constructor_elt, va_gc>`: used to build aggregate and array initializers for `CONSTRUCTOR` nodes.
- `build_zero_init_1`, `build_zero_init`, `build_value_init`, `build_value_init_noctor`: central routines for standard-mandated zero/value initialization.
- `emit_mem_initializers`, `sort_mem_initializers`, `perform_member_init`: constructor-time orchestration for base/member initialization, diagnostics, and cleanup registration.
- `initialize_vtbl_ptrs`, `dfs_initialize_vtbl_ptrs`, `expand_virtual_init`: hierarchy walk that writes vptrs into the object layout after base construction setup.
- `build_aggr_init`, `expand_default_init`, `expand_aggr_init_1`: aggregation layer that chooses between constructor calls, direct init, list init, and array initialization.
- `build_new`, `build_new_1`: semantic lowering for scalar and array `new`, including allocation lookup, overflow/bounds checks, cookie handling, initialization, and EH cleanup.
- `build_delete`, `build_vec_delete`, `build_vec_init`, `push_base_cleanups`: destruction and deallocation support for scalars, arrays, partially constructed objects, and class teardown.
- `hash_set<tree> uninitialized`: tracks still-uninitialized fields during constructor member initialization so warnings and diagnostics can be issued accurately.
- `TARGET_EXPR`, `CONSTRUCTOR`, `INIT_EXPR`, `COMPOUND_EXPR`, `TRY_FINALLY_EXPR`, `STMT_EXPR`: recurring GCC tree forms used to encode side-effecting initialization sequences.

## Control Flow
Initialization work is organized around a few major pipelines.

For zero/value initialization, `build_zero_init_1` recursively descends type structure. Scalars become constant zero expressions, pointer-like types become null, class/union types become `CONSTRUCTOR` nodes over fields, and arrays become range-based constructors. `build_value_init` first checks whether class initialization needs an actual constructor call; if so, it creates an aggregate-init expression and may request zero-first semantics for implicit default constructors. Otherwise it defers to `build_value_init_noctor`, which recursively synthesizes initializer trees without invoking ctors.

For constructor bodies, `emit_mem_initializers` is the top-level driver. It precomputes the set of uninitialized fields, handles the delegating-constructor special case, sorts explicit mem-initializers into actual execution order through `sort_mem_initializers`, then executes base initialization followed by vptr initialization and finally member initialization. `sort_mem_initializers` reconstructs the standard order: virtual bases, direct bases, then data members, while also diagnosing reorderings, duplicate initializers, and invalid multiple union-member initializations. `perform_member_init` then handles the per-field cases: NSDMI fallback, empty/value init, array initialization, class constructor dispatch, reference lifetime extension, warning generation, and destructor cleanup registration.

Vtable setup happens through `initialize_vtbl_ptrs`, which walks the inheritance graph with `dfs_walk_once`. `dfs_initialize_vtbl_ptrs` skips bases that do not contain vptrs and computes adjusted base pointers before calling `expand_virtual_init`. This happens after base construction sequencing so virtual base and primary-base layout state is usable.

`build_new` and `build_new_1` implement the full `new` expression path. `build_new` first handles template/dependent cases, deduced `auto`, array bound validation/deduction, and type completeness. `build_new_1` then determines whether the operation is scalar or array new, folds element counts, computes allocation size and optional cookie storage, chooses class-specific or global allocation functions, prepares alignment arguments, and emits overflow/runtime size checks. After allocation it optionally emits object clobbers, constructs cookie stores, builds scalar or vector initialization code, and wraps deallocation in EH sentry logic if construction can throw. The final result is composed as nested `COMPOUND_EXPR`s returning the adjusted pointer value.

Array initialization is concentrated in `build_vec_init`. It creates a statement-expression shell with `begin_init_stmts`/`finish_init_stmts`, canonicalizes initializer shapes, optionally fast-paths trivial array copies/constructor stores, and otherwise emits a loop over elements. If element destruction is needed and exceptions are enabled, it pre-installs an EH cleanup that calls `build_vec_delete_1` for partially constructed elements. The loop body handles array-to-array copying, explicit list elements, string literal bulk stores, default/value initialization of remaining elements, and constant-initializer extraction for static storage.

Destruction follows the dual path. `build_delete` handles scalar delete semantics: type completeness checks, virtual/non-virtual destructor selection, deallocation lookup, null checks, and `TRY_FINALLY_EXPR` wrapping so deallocation happens even if destruction throws. `push_base_cleanups` is used at destructor entry to register deferred cleanups for virtual bases, non-virtual bases, and members in reverse teardown order. `build_vec_delete` handles array destruction/deallocation for array objects and array cookies.

## Dependencies
- Front-end core headers: `cp-tree.h` provides most tree predicates, class/lambda/type helpers, lookup flags, and declaration metadata used throughout.
- GCC generic support: `coretypes.h`, `system.h`, `target.h`, `stor-layout.h`, `pointer-query.h`, `varasm.h`, and `gimplify.h` support size/layout queries, target ABI hooks, and lowering constraints.
- Diagnostics/runtime option helpers: `intl.h`, `attribs.h`, `asan.h`, and `c-family/c-ubsan.h`.
- Shared front-end globals and conventions: heavy reliance on `current_class_type`, `current_function_decl`, `current_class_ptr`, `current_class_ref`, `processing_template_decl`, `flag_exceptions`, dialect flags, and warning flags.
- Target hooks: `targetm.cxx.get_cookie_size()` and `targetm.cxx.cookie_has_size()` influence array cookie layout and thus ABI-visible code generation.

## Integration Points
- Constructor parsing and semantic analysis feed this file mem-initializer lists and subobject descriptors; `emit_mem_initializers` turns those into body statements.
- The class model from `cp-tree` and BINFO inheritance graphs are consumed by `initialize_vtbl_ptrs`, `sort_mem_initializers`, and cleanup setup.
- Overload resolution and special member lookup integrate through calls such as `build_special_member_call`, `lookup_fnfields`, `build_new_method_call`, and `build_operator_new_call`.
- Exception handling and cleanup infrastructure integrate through `TARGET_EXPR_CLEANUP`, `finish_eh_cleanup`, `finish_decl_cleanup`, and `TRY_FINALLY_EXPR`.
- Constant evaluation and static initialization interact through `maybe_constant_init`, `DECL_INITIAL`, `TREE_CONSTANT`, and the constexpr-oriented wrapper path in `maybe_wrap_new_for_constexpr`.
- The back end receives normalized `tree` expressions from this file, so bugs here propagate into gimplification, optimization, and final code generation.

## Risks
- This file is ABI-sensitive. Array cookies, vptr setup order, base construction order, and destructor/deallocation pairing all affect generated code and binary compatibility.
- The logic is highly stateful. Many routines depend on global front-end state such as current function/class scope, template mode, dialect version, and warning mode; incorrect reentrancy assumptions or state leakage could miscompile unrelated constructs.
- Error recovery is delicate. Several paths continue after diagnostics to preserve tree shape; partial failures can leave `error_mark_node` or malformed initializers propagating into later phases.
- There are many feature interactions: constexpr new, extended alignment, aggregate paren-init, NSDMI, delegating constructors, abstract classes, union members, reference lifetime extension, and sanitizers all branch the behavior.
- `build_vec_init` and `build_new_1` are especially complex and mix optimization fast paths with semantic rules and EH cleanup generation, which increases the chance of regressions in corner cases.

## Test/Build Signals
- The file contains many explicit diagnostics and warning paths (`-Wreorder`, `-Winit-self`, `-Weffc++`, `-Wdelete-non-virtual-dtor`, `-Waligned-new`, `-Wdelete-incomplete`, `-Winit-list-lifetime`, etc.), which implies existing GCC tests likely validate textual diagnostics as well as codegen behavior.
- Numerous comments cite defect reports and papers (`DR1658`, `P0960`, `P1009`) and bug references (`PR94376`, `c++/121068`), indicating conformance and regression tests are expected to be tied closely to specific branches here.
- The use of target hooks and ABI-version-sensitive behavior means successful validation needs both front-end semantic tests and target-aware execution/codegen coverage.
- The file’s dependency on `TREE_CONSTANT`, `DECL_INITIAL`, and constexpr wrappers suggests build signals include both compile-only tests for constant folding and runtime tests for construction/destruction behavior.
