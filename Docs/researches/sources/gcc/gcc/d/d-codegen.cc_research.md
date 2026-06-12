# Research: sources/gcc/gcc/d/d-codegen.cc

## Purpose
This is the main tree-building and lowering utility file for the D frontend. It translates DMD semantic objects and expressions into GCC `tree` nodes, manages calling conventions and aggregate operations, implements D-specific comparisons and bounds checks, and constructs closure/static-chain machinery for nested functions and nested aggregates.

## Important APIs/data structures
- Location/context helpers: `make_location_t`, `d_decl_context`, `copy_aggregate_type`.
- Declaration/parameter ABI helpers: `declaration_reference_p`, `declaration_type`, `parameter_reference_p`, `parameter_type`.
- Constant/type builders: `build_integer_cst`, `build_float_cst`, `d_array_value`, `build_delegate_cst`, `build_typeof_null_value`.
- Expression normalization helpers: `d_save_expr`, `stabilize_expr`, `build_address`, `d_mark_addressable`, `d_mark_used`, `d_mark_read`.
- Memory/libcall helpers: `build_memcmp_call`, `build_memcpy_call`, `build_memset_call`, `build_clear_padding_call`.
- D semantic comparison helpers: `identity_compare_p`, `build_float_identity`, `build_struct_comparison`, `build_array_struct_comparison`.
- Constructor/layout helpers: `build_struct_literal`, `build_padded_constructor`, `component_ref`, `build_assign`, `modify_expr`, `build_condition`, `compound_expr`.
- Pointer/aggregate access helpers: `indirect_ref`, `build_deref`, `build_pointer_index`, `build_offset`, `build_memref`, `build_array_set`, `build_array_from_val`, `build_array_from_exprs`.
- Runtime check helpers: `build_assert_call`, `build_array_bounds_call`, `build_bounds_index_condition`, `build_bounds_slice_condition`, `array_bounds_check`, `build_trap_call`.
- Call generation: `get_function_type`, `call_side_effect_free_p`, `call_by_alias_p`, `d_build_call_expr`, `d_build_call`, `build_float_modulus`.
- Nested context/closure support: `build_vthis_function`, `get_frame_for_symbol`, `build_vthis`, `build_frame_type`, `build_closure`, `get_frameinfo`, `get_framedecl`.
- Implicit frame metadata is stored in D-specific tree nodes like `FUNCFRAME_INFO` and per-decl lang-specific fields accessed through macros in `d-tree.h`.

## Control flow
This file does not own one top-level pass; instead it provides the code-generation substrate used by expression builders and declaration emitters elsewhere. Early helpers map frontend source locations and declaration contexts to GCC equivalents. Type/parameter helpers encode D ABI rules such as lazy delegates, by-ref parameters, hidden `this`, and array-decayed `va_list`.

The middle of the file contains expression-building primitives and D-specific lowering rules. Struct comparisons choose between memcmp-style bitwise comparison and recursive fieldwise comparison based on padding safety from `identity_compare_p()`. Constructor-building logic reshapes flat initializers into exact backend field layouts, including anonymous fields and overlap checking.

Call generation in `d_build_call()` evaluates arguments left-to-right, applies parameter conversions, handles invisible references for addressable aggregates, rewrites complex/native interop, short-circuits `noreturn` arguments, expands intrinsics, and wraps aggregate returns in temporaries when needed.

The latter third handles nested function implementation. `get_frameinfo()` decides whether a function needs a stack frame, closure, or inherited static chain. `build_frame_type()` materializes the frame record layout from closure variables. `build_closure()` allocates either heap closure storage or a stack frame temp, initializes the outer chain, and copies captured values. `get_frame_for_symbol()`, `build_vthis()`, and `get_framedecl()` walk outward through nested functions and aggregates to recover the correct enclosing context pointer.

## Dependencies
- Heavy use of DMD AST classes: `Declaration`, `Parameter`, `FuncDeclaration`, `StructDeclaration`, `ClassDeclaration`, `Expression`, `Type`, `TemplateInstance`, and semantic predicates like `dmd::isLvalue`, `dmd::hasNestedFrameRefs`, `dmd::needsClosure`.
- GCC tree and middle-end interfaces: `tree.h`, `fold-const.h`, `gimple-expr.h`, `varasm.h`, `stor-layout.h`, `function.h`, `attribs.h`, `target.h`, `diagnostic.h`.
- D backend headers `d-tree.h` and dependent lang-specific macros and decl/type payloads.
- Runtime/libcall selection and builtin declarations supplied elsewhere in the D frontend.

## Integration points
- Called from expression emitters and declaration emitters across the D frontend, especially `build_expr`, `build_decl_tree`, and builtin/CTFE adapters.
- Feeds GCC lowering and gimplification by producing canonical `tree` shapes that `d-gimplify.cc` expects.
- Consults target hooks for vector support, callee-destroys-args behavior, runtime check strategy, and ABI details.
- Interacts with `d-convert.cc` for semantic conversions and `d-lang.cc` for lang-specific type lookups and preserved tree ownership.

## Risks
- This file encodes many ABI-sensitive rules directly; regressions here can silently corrupt calls, aggregate passing, closure capture, or nested access.
- Frame/closure handling depends on semantic-phase invariants like `closureVars`, `requiresClosure`, and `vthis` being finalized correctly; stale frontend state yields bad static-chain trees.
- Struct comparison logic deliberately bypasses strict aliasing and can reinterpret fields bitwise; it relies on D frontend assumptions, not generic C aliasing rules.
- Aggregate initialization reshaping is complex around anonymous aggregates and overlapping fields; malformed initializers can trigger diagnostics late in lowering.
- Call-building handles several exceptional cases (`noreturn`, invisible refs, native complex, nested delegates); missed cases tend to fail as miscompiles rather than obvious build breaks.

## Test/build signals
- Successful code generation for nested functions, delegates, struct literals, array bounds checks, and aggregate ABI scenarios exercises this file heavily.
- Runtime behavior of captured variables, contract code, nested class instantiation, and struct equality are strong functional signals.
- GCC assertions and explicit errors here catch several invariants: missing nested bodies, inaccessible frames, overlapping initializers, and unsupported floating modulo types.
- Gimplification and later middle-end passes succeeding on generated trees is an implicit build signal that shapes produced here are valid.
