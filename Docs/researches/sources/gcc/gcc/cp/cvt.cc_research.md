# Research: sources/gcc/gcc/cp/cvt.cc

## Purpose

`cvt.cc` is the C++ frontend's central conversion engine. It implements language-level conversions among scalars, pointers, references, class types, pointer-to-member forms, and void contexts; drives user-defined conversion lookup where needed; preserves C++-specific semantics such as base-path adjustments and reference binding rules; and emits many of the frontend's conversion diagnostics and warnings.

## Important APIs/Data Structures

- `cp_convert(tree type, tree expr, tsubst_flags_t complain)`: standard frontend entry point for general C++ conversion, delegating to `ocp_convert`.
- `ocp_convert(tree type, tree expr, int convtype, int flags, tsubst_flags_t complain)`: master dispatcher that selects pointer, integer, bool, real, complex, vector, aggregate, and void conversion paths.
- `convert_to_reference(tree reftype, tree expr, int convtype, int flags, tree decl, tsubst_flags_t complain)`: reference-binding implementation including direct binding, temporary materialization, reinterpret-reference cases, and fallback initialization conversion.
- `cp_convert_to_pointer(...)` and `convert_to_pointer_force(...)`: pointer/pointer-to-member conversion helpers that handle inheritance adjustments, qualifier changes, null constants, integral-to-pointer conversions, and access-control-bypassing forced conversions.
- `build_up_reference(...)`: forms the address-based reference binding result, creating temporaries when required and applying protected base adjustments.
- `build_type_conversion(tree xtype, tree expr)`: wrapper around user-defined conversion lookup for class-type conversions.
- `cp_fold_convert(tree type, tree expr)`: fold-aware conversion helper that preserves overflow and warning state and handles pointer-to-member constants specially.
- `convert_to_void(tree expr, impl_conv_void implicit, tsubst_flags_t complain)`: discards values under C++ rules while still evaluating side effects and issuing `nodiscard` / volatile / unused-value diagnostics.
- `build_expr_type_conversion(int desires, tree expr, bool complain)`: selects a class conversion yielding one of a constrained set of expression categories.
- `type_promotes_to(tree type)`, `can_convert_qual(...)`, `perform_qualification_conversions(...)`, `fnptr_conv_p(...)`, and `strip_fnptr_conv(...)`: targeted helpers for promotions and specialized standard-conversion checks.

## Control Flow

The file is organized around `ocp_convert`. After guarding against error operands, compound expressions, incomplete target hooks, and constant folding opportunities, it dispatches by target type category. Same-type and same-main-variant cases are short-circuited early, with special handling for complex types, vectors, `TARGET_EXPR`, and constructors so the frontend does not wrap class temporaries in unnecessary `NOP_EXPR`s.

Pointer-like conversions flow through `cp_convert_to_pointer`. That helper first gives class operands a chance to use user-defined conversions, then handles function/member-function legacy cases, inheritance-aware pointer adjustments through `lookup_base` and `build_base_path`, pointer-to-member conversions via `convert_ptrmem`, null pointer constants, and integral-to-pointer conversion via size-matched intermediate integer types. `convert_to_pointer_force` reuses the same logic but allows private/protected base conversions needed by reference binding and similar internal paths.

Reference conversion is handled separately in `convert_to_reference`. It checks standard convertibility, optionally searches for a user-defined lvalue conversion on class operands, enforces qualifier and non-const lvalue-reference rules with `diagnose_ref_binding`, supports reinterpret-style lvalue-to-reference casts by converting through a pointer, and otherwise falls back to initialization conversion before `build_up_reference` forms the final bound reference.

Scalar and aggregate conversions stay inside `ocp_convert`. Integral and boolean targets trigger enum-range diagnostics, `void`-to-`bool` rejection, scoped-enum special cases, and `cp_truthvalue_conversion`. Real, complex, and vector conversions can still route through class conversion operators first. Record and union targets use either constructor calls or user-defined conversion sequences, depending on initialization mode and whether copy-initialization is restricted to converting constructors.

Void conversion is its own substantial pipeline. `convert_to_void` strips parenthesized references, rejects invalid pseudo-destructor uses, forces concept checks when necessary, marks discarded uses, recursively rebuilds `COND_EXPR` and `COMPOUND_EXPR`, preserves constructor/destructor call behavior, issues `nodiscard` warnings through `maybe_warn_nodiscard`, and treats volatile dereferences carefully so discarded expressions do not accidentally suppress semantically significant diagnostics.

The tail of the file provides specialized support utilities used by templates, overload resolution, and diagnostics: expression-category conversions (`build_expr_type_conversion`), promotions (`type_promotes_to`), qualification checks (`can_convert_qual`), transaction-safety and `noexcept` function-pointer conversions, and callee extraction helpers used both here and by other frontend code.

## Dependencies

- Depends heavily on `cp-tree.h` for C++ type predicates, expression category helpers, constructor/call builders, inheritance queries, and declaration metadata.
- Uses shared conversion infrastructure from `convert.h` and target hooks from `target.h`.
- Uses `stor-layout.h` for size/mode reasoning during pointer-width and promotion conversions.
- Uses `flags.h`, `attribs.h`, and diagnostic utilities for warning gating, `nodiscard` lookup, and location-aware error emission.
- Uses `escaped_string.h` and `gcc-urlifier.h` to format attribute-driven diagnostics with escaped messages and source-linked notes.

## Integration Points

- Acts as the core conversion layer for semantic analysis, overload resolution, initialization, and template substitution throughout the C++ frontend.
- Feeds later lowering by constructing canonical GCC tree nodes such as `NOP_EXPR`, `CONVERT_EXPR`, `COMPOUND_EXPR`, `TARGET_EXPR`, and constructor calls.
- `cp_get_callee*` helpers are shared with warning logic that needs stable callee identification even through constexpr folding and local-decl aliasing.
- The user-defined conversion path depends on overload machinery and constructor building in other C++ frontend modules.
- Function-pointer conversion helpers integrate with language features like `noexcept` types and transactional memory.

## Risks

- This file encodes a large fraction of standard conversion semantics in one place. Small changes can shift overload resolution, initialization viability, or diagnostics across the frontend.
- Many branches depend on flag combinations such as `CONV_STATIC`, `CONV_IMPLICIT`, `CONV_REINTERPRET`, `LOOKUP_ONLYCONVERTING`, and `tf_warning`; bugs often come from using the right conversion rule in the wrong context.
- Pointer and reference conversions rely on correct base-path lookup and qualifier handling. Subtle mistakes can compile invalid inheritance conversions or reject valid ones.
- `convert_to_void` mixes semantic preservation with warning policy, especially for volatile objects and discarded values; regressions here may not change codegen but can change conformance-sensitive diagnostics.
- The file contains several folding shortcuts and tree-shape rewrites, so incorrect canonicalization can surface later as optimizer-visible mis-typed trees rather than immediate frontend failures.

## Test/Build Signals

- The file emits many diagnostics directly: invalid conversions, enum-range warnings, qualifier discards, `nodiscard` notes, unused-value warnings, and volatile/incomplete dereference warnings. Diagnostic tests are a primary signal.
- Conversion behavior spans standard, static, C-style, and reinterpret-style casts, plus implicit initialization, so coverage needs those contexts separately.
- Inheritance-aware pointer/reference adjustment and pointer-to-member conversion paths are clear ABI-sensitive test targets.
- Feature gates such as `flag_noexcept_type`, `flag_tm`, and scoped-enum ABI warnings indicate build coverage should include dialect and ABI-version variations.
- Because `cp_fold_convert` and `ocp_convert` deliberately preserve overflow and warning bits, constant-expression regression tests around folded conversions are also relevant.
