# Research: sources/gcc/gcc/rust/backend/rust-tree.cc

## Purpose
This file is a large Rust-specific tree utility layer built on top of GCC internals. It adapts or forks substantial pieces of GCC C/C++ frontend tree logic so the Rust frontend can reuse GCC tree operations, type queries, constant-expression checks, diagnostics, global tree initialization, overload helpers, gimplification support, and layout/qualification predicates without depending directly on the C++ frontend implementation units.

## Important APIs/data structures
- Global tree storage:
  - `tree c_global_trees[CTI_MAX]`
  - `tree cp_global_trees[CPTI_MAX]`
  - `fixed_trees` and `global_tree_arys[]` for module/global initialization.
- Expression-use and value-category helpers near the top of the file:
  - `mark_exp_read`, `convert_from_reference`, `mark_use`, `mark_rvalue_use`, `mark_lvalue_use`, `mark_lvalue_use_nonread`, `mark_discarded_use`, `convert_to_void`, `maybe_warn_nodiscard`
  - `expr_loc_or_loc`, `expr_loc_or_input_loc`, `get_fndecl_from_callee`
  - `pointer_offset_expression`
- Tree traversal and location helpers:
  - `rs_walk_subtrees`, `rs_expr_location`
- Type/class/property predicates and comparisons:
  - examples include `is_really_empty_class`, `is_empty_class`, `builtin_valid_in_constant_expr_p`, `decl_maybe_constant_var_p`, `rs_type_quals`, `comptypes`, `structural_comptypes`, `similar_type_p`, `reference_related_p`, `layout_compatible_type_p`, `std_layout_type_p`
- Name/overload/member helpers:
  - `is_overloaded_fn`, `ovl_make`, `lookup_add`, `member_vec_*`, `extract_conversion_operator`, `fields_linear_search`, `get_fns`, `get_first_fn`, `really_overloaded_fn`
- Constant evaluation and completion helpers:
  - `decl_constant_value`, `decl_constant_var_p`, `complete_type`, `complete_type_or_maybe_complain`, `complete_type_or_else`
- Addressability, lvalue/rvalue, and conversion helpers:
  - `build_address`, `lvalue_kind`, `rvalue`, `cp_fold_maybe_rvalue`, `cp_fold_rvalue`
- Builtin/type-registration helpers:
  - `init_modules`, `registered_builtin_types`, `c_common_type_for_mode`, `finish_underlying_type`, `fold_builtin_is_corresponding_member`
- Internal structs and static state:
  - examples include `find_parameter_pack_data`, `cplus_array_info`, and `satisfying_constraint`.

## Control flow
The file is organized as a library of mostly independent utilities, with several major control-flow clusters:
1. Early expression-marking logic walks tree operands recursively to preserve read/use semantics, strip reference wrappers when appropriate, and emit unused/nodiscard diagnostics.
2. Module/global initialization code builds a visited set of global trees and pushes “interesting” nodes into `fixed_trees`.
3. A large middle section ports GCC C++ frontend algorithms almost verbatim, with each function handling one narrow semantic task such as type comparison, empty-class reasoning, overload lookup, or constant-value extraction.
4. Later sections provide Rust-accessible wrappers around GCC completion, lvalue/rvalue folding, builtin source-location handling, corresponding-member checks, and layout compatibility decisions.

The dominant style is functional utility code rather than one linear pipeline. Many routines recurse over trees, branch on `TREE_CODE`, and mirror GCC C++ frontend behavior with Rust-specific naming and minor adaptations.

## Dependencies
- Extensive GCC internal headers, including but not limited to:
  - `fold-const.h`, `stringpool.h`, `attribs.h`, `stor-layout.h`, `diagnostic.h`, `convert.h`, `gimple-expr.h`, `gimplify.h`, `function.h`, `target.h`, `cgraph.h`, `output.h`, `memmodel.h`, `tm_p.h`
- Rust-facing declaration header `rust-tree.h`
- Core GCC tree macros and structures throughout the file.
- Many sections explicitly note they are forked from GCC C-family or C++ frontend sources such as `c-common.cc`, `tree.cc`, `typeck.cc`, `decl.cc`, `constexpr.cc`, `module.cc`, `semantics.cc`, `call.cc`, and others.

## Integration points
- `rust-intrinsic-handlers.cc` consumes `pointer_offset_expression`, and other Rust backend files can rely on the same shared tree semantics through `rust-tree.h`.
- This file acts as a compatibility shim between the Rust frontend and GCC’s expectations for tree manipulation, type identity, and constant evaluation.
- The module/global initialization helpers integrate Rust into GCC’s broader global-tree/module machinery.
- Diagnostics emitted here feed directly into compiler user feedback for discarded values, incomplete volatile accesses, nodiscard misuse, and type-completion failures.

## Risks
- The file is very large and largely fork-based, so divergence from upstream GCC semantics is a major maintenance risk. The numerous `// forked from ...` markers show intentional code copying rather than direct reuse.
- Many branches end in `rust_unreachable`, which is appropriate for internal invariants but can make unsupported GCC tree shapes fail hard.
- Because the file spans many unrelated domains, localized changes can have broad semantic impact on type checking, constexpr handling, lvalue/rvalue rules, and diagnostics.
- The top-level `mark_use` logic contains a notable unconditional `if (reject_builtin) return error_mark_node;`; that means caller conventions are critical, because a wrong flag could short-circuit use-marking altogether.
- Some comments preserve upstream `FIXME` concerns, such as dependent-name qualification nuances, indicating known semantic rough edges.

## Test/build signals
- This file’s strongest signal is breadth: many compiler subsystems will fail or regress if these utilities drift, so it benefits from broad frontend and backend regression coverage rather than a single focused test suite.
- Embedded warnings and diagnostics indicate concrete observable behaviors to test:
  - nodiscard warnings
  - discarded-value warnings
  - incomplete volatile object warnings
  - constant-expression builtin acceptance
  - type completion failure notes
- The many upstream-fork annotations provide a roadmap for differential testing against GCC C++ behavior where Rust intends to reuse the same semantics.
- Build-time integration also depends on GCC internal API stability. Header or macro changes upstream can break this file in many small places because it directly reaches into tree internals.
