# Research: sources/gcc/gcc/cp/typeck2.cc

## Purpose
`cp/typeck2.cc` is a large C++ front-end semantic-construction file focused on initializer processing, incomplete/abstract type diagnostics, base/member access construction, functional casts, exception specification merging, and init-expression formation. It sits on the boundary between parsing/semantic analysis and the tree representation used by later front-end and middle-end stages.

## Important APIs/data structures
- Diagnostic and type-check helpers:
  - `error_not_base_type`
  - `binfo_or_else`
  - `cxx_readonly_error`
  - `abstract_virtuals_error` overloads
  - `cxx_incomplete_type_inform`
  - `cxx_incomplete_type_diagnostic`
  - `cxx_incomplete_type_error`
- Initializer handling:
  - `split_nonconstant_init`, `store_init_value`
  - `check_narrowing`
  - `digest_init_r`, `digest_init`, `digest_init_flags`
  - `massage_init_elt`
  - `process_init_constructor_array`
  - `process_init_constructor_record`
  - `process_init_constructor_union`
  - `process_init_constructor`
- Expression construction:
  - `build_scoped_ref`
  - `build_x_arrow`
  - `build_m_component_ref`
  - `build_functional_cast_1`
  - `build_functional_cast`
  - `cp_build_init_expr`
- Exception-spec logic:
  - `add_exception_specifier`
  - `merge_exception_specifiers`
  - `require_complete_eh_spec_types`
- Common data representations are GCC `tree` nodes, `constructor_elt` vectors, `binfo` trees, and numerous front-end global/type helpers from `cp-tree.h`.

## Control flow
This file has several distinct semantic pipelines.

For initializer digestion:
1. Callers enter through `digest_init`/`digest_init_flags`.
2. `digest_init_r` classifies the target type and initializer form.
3. Aggregate brace-initializers are normalized by `process_init_constructor`.
4. That dispatcher routes to array, record, or union handlers, each of which:
   - massages element initializers with `massage_init_elt`,
   - fills omitted members/elements according to C++ rules,
   - tracks `PICFLAG_*` properties describing constancy, side effects, and simple/static suitability.
5. `process_init_constructor` writes back `TREE_CONSTANT`, `TREE_STATIC`, and `TREE_SIDE_EFFECTS`, or lowers to `VEC_INIT_EXPR` when trailing default initialization must be deferred to a loop.

For diagnostics:
1. Invalid base use goes through `binfo_or_else` and `error_not_base_type`.
2. Abstract-type usage is reported through `abstract_virtuals_error`, which can also enumerate pure virtuals once.
3. Incomplete-type uses route through `cxx_incomplete_type_diagnostic`, which tailors wording by tree code and calls `cxx_incomplete_type_inform` for declaration context.

For expression construction:
1. `build_scoped_ref` resolves a datum through a named base subobject.
2. `build_x_arrow` repeatedly follows overloaded `operator->` until it reaches an actual pointee or diagnoses delegation cycles/errors.
3. `build_functional_cast_1` distinguishes type-based constructor syntax from C-style cast semantics, handles `auto(x)` rules, array/reference restrictions, value-initialization, and class constructor calls.
4. `cp_build_init_expr` marks elidable target expressions before building an `INIT_EXPR`.

For exception specifications:
1. `add_exception_specifier` validates and deduplicates one specifier.
2. `merge_exception_specifiers` unions two lists while preserving `noexcept` positioning and relative strictness.
3. `require_complete_eh_spec_types` enforces completeness at call/definition time.

## Dependencies
- Heavy dependence on `cp-tree.h` for C++ front-end trees, semantic helpers, diagnostics, and language globals.
- `stor-layout.h`, `varasm.h`, and `target.h` support layout, constant-initializer, and target-dependent decisions.
- `gcc-rich-location.h` improves certain diagnostics with fix-it hints.
- `intl.h` supplies translatable diagnostic strings.

## Integration points
- Invoked broadly by C++ parsing and semantic analysis when building expressions and initializing variables, fields, temporaries, arrays, unions, and aggregates.
- Produces normalized `tree` forms consumed later by gimplification and code generation.
- Interacts with template processing, module lookups, aggregate initialization rules, copy elision decisions, and exception-specification handling across the C++ front end.
- Diagnostic routines here define much of the user-visible error wording for invalid C++ type and initialization scenarios.

## Risks
- This file encodes many standard-sensitive corner cases across C++ versions, including C++14 aggregate NSDMI, C++17 aggregate bases, and C++23 `auto(x)` support; small edits can cause broad conformance regressions.
- The initializer logic mutates constructor trees in place and infers constancy/static suitability through `PICFLAG_*`, so incorrect flag propagation can affect both semantics and backend constant emission.
- Several paths are template-aware or module-aware, which increases the risk of context-sensitive bugs that only appear during instantiation or cross-module lookup.
- Copy-elision and placeholder-boundary handling are delicate because they affect later lowering rather than immediate diagnostics.
- The file is large and multi-purpose, so unrelated semantic changes can have surprising interactions through shared helpers like `massage_init_elt` and `digest_init_r`.

## Test/build signals
- Build signal: this translation unit is central to the C++ front end and depends on a wide cross-section of front-end tree helpers.
- Strong behavioral signals come from C++ conformance tests covering aggregate initialization, narrowing, references, abstract/incomplete types, overloaded `operator->`, casts, exception specifications, and diagnostics.
- Many regressions are best observed through exact error text and tree-shape behavior rather than runtime execution, because this file mostly establishes semantic form before lowering.
