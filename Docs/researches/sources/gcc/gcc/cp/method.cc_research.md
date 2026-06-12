# Research: sources/gcc/gcc/cp/method.cc

## Purpose

`method.cc` is the GCC C++ front-end implementation file for synthesized and special member function handling, thunk creation/emission, defaulted comparison generation, and a large portion of semantic trait queries that depend on constructor/assignment/destructor viability. It sits at the boundary between class semantics, ABI-driven thunk generation, and callable/member synthesis.

## Important APIs/Data Structures

- Thunk and alias entry points
  - `init_method()`: initializes method-handling support by calling `init_mangle()`.
  - `make_thunk(tree function, bool this_adjusting, tree fixed_offset, tree virtual_offset)`: creates or reuses a thunk declaration attached to a function.
  - `finish_thunk(tree thunk)`: assigns the final mangled name and resolves covariant-thunk aliasing.
  - `make_alias_for(tree target, tree newid)` and `make_alias_for_thunk(tree function)`: create local alias decls/cgraph aliases for thunk targets.
  - `use_thunk(tree thunk_fndecl, bool emit_p)`: materializes the thunk in the call graph and optionally emits it.

- Special member synthesis helpers
  - `type_has_trivial_fn`, `type_set_nontrivial_flag`, `trivial_fn_p`: classify triviality of special members.
  - `do_build_copy_constructor`, `do_build_copy_assign`: build bodies for defaulted copy/move constructor and assignment operators.
  - `synthesized_method_walk`: core semantic walk across bases and members to determine exception specification, triviality, deletedness, and constexpr status.
  - `synthesize_method`, `maybe_synthesize_method`: emit the actual function body when needed.
  - `implicitly_declare_fn`, `lazily_declare_fn`: create implicit special-member declarations and attach them to the class.
  - `defaulted_late_check`, `defaultable_fn_check`, `maybe_delete_defaulted_fn`: validate explicitly defaulted declarations against the implicit form.

- Comparison/defaulted operator support
  - `build_comparison_op`: synthesizes defaulted `==`, `<=>`, and comparison-relational operators using C++20 rules.
  - Comparison helpers such as `lookup_comparison_result`, `cat_tag_for`, `spaceship_type`, `genericize_spaceship`, `common_comparison_type`, and `do_one_comp`.

- Trait/viability queries
  - `build_trait_object`, `build_invoke`, `get_dtor`, `locate_ctor`, `get_default_ctor`, `get_copy_ctor`, `get_copy_assign`
  - `assignable_expr`, `constructible_expr`, `destructible_expr`, `is_xible`, `is_trivially_xible`, `is_nothrow_xible`, `is_convertible`, `is_nothrow_convertible`, `ref_xes_from_temporary`
  These support language and library traits by performing semantic probes using the same overload/special-member machinery.

- Core GCC data structures used throughout
  - `tree`: universal front-end AST/decl/type node
  - `binfo`: base-class layout/inheritance metadata stored in `tree`
  - `cgraph_node` / `symtab_node`: callgraph and symbol table integration for emitted functions, aliases, and thunks
  - `special_function_kind`: enum classifying default constructor, copy/move ctor, copy/move assignment, destructor, inheriting ctor, and comparison

## Control Flow

The file has several major control-flow clusters.

### 1. Thunk lifecycle

1. `make_thunk` validates the target function and adjustment kind, scales virtual offsets when needed, and checks `DECL_THUNKS(function)` for an existing equivalent thunk.
2. If no match exists, it builds a fresh artificial `FUNCTION_DECL`, copies language-specific state from the target, records thunk metadata (`THUNK_TARGET`, fixed/virtual offsets, thunk kind), and chains it into the target’s thunk list.
3. `finish_thunk` mangles the thunk name and folds equivalent covariant result thunks into aliases by comparing names against sibling thunks.
4. `use_thunk` is the emission path:
   - exits early if already emitted or transformed
   - recursively processes thunk targets that are themselves thunks
   - marks the target as used/addressable
   - optionally creates a local alias for the target
   - clones parameter decls onto the thunk decl
   - creates the backend thunk node through `cgraph_node::create_thunk`
   - mirrors linkage/visibility/COMDAT properties from the target

This is ABI-sensitive code; all thunks must exist before the target function is emitted.

### 2. Synthesizing defaulted constructors and assignment

`synthesize_method` is the main dispatcher once a special member must be defined:

1. Normalize source location and clone handling.
2. Enter function-building state with `start_preparsed_function`.
3. Dispatch by function kind:
   - assignment operator -> `do_build_copy_assign`
   - constructor with parameters -> `do_build_copy_constructor`
   - defaulted comparison -> `build_comparison_op`
   - otherwise generate an empty body after prior semantic deduction
4. Finish the function body, mark module ownership, and hand it to expansion/deferred compilation if not deleted.

`do_build_copy_constructor` has two branches:
- trivial case: bulk-copy object representation, with special handling to avoid copying tail padding or the lone padding byte of empty classes
- nontrivial case: build base mem-initializers first, then member initializers, preserving cv/ref semantics and using `move` for move constructors where legal

`do_build_copy_assign` mirrors that structure:
- trivial case: direct object assignment
- nontrivial case: assign direct bases first, then non-static data members, rejecting const/reference members and preserving move semantics

### 3. Deciding whether a synthesized/defaulted member is trivial, deleted, constexpr, or noexcept

`synthesized_method_walk` is the central semantic analyzer. It walks:
- direct and virtual bases via `synthesized_method_base_walk`
- fields and anonymous aggregates via `walk_field_subobs`
- called subobject special members via `process_subob_fn`

During the walk it accumulates:
- exception specification
- triviality
- deletedness
- constexpr viability
- inherited constructor provenance where relevant

This walk is reused in multiple contexts:
- implicit declaration (`implicitly_declare_fn`)
- explicit defaulting checks (`defaulted_late_check`)
- deleted-function explanation (`maybe_explain_implicit_delete`)
- constexpr diagnostics (`explain_implicit_non_constexpr`)
- inheriting constructor deduction (`deduce_inheriting_ctor`)
- defaulted exception specification inference (`get_defaulted_eh_spec`)

### 4. Defaulted comparison synthesis

`build_comparison_op` implements C++20 defaulted comparison semantics:

1. Determine the operator kind (`==`, `<=>`, `!=`, `<`, `<=`, `>`, `>=`).
2. Reject forms that are immediately ill-formed for the class shape, such as unions with variant members.
3. Build comparisons over base subobjects first, then member subobjects.
4. For arrays, either generate indexed references or runtime loops for multi-element arrays during definition.
5. For `==` and `<=>`, short-circuit across the collected comparisons and return the first non-equal comparison result.
6. If any member/base comparison is invalid, mark the function deleted instead of producing a bad body.

This path doubles as semantic validation and body synthesis; unlike older special members, deletedness is often discovered while building the actual comparisons.

### 5. Lazy implicit declaration flow

1. `lazily_declare_fn` determines `const`-reference flavor for copy members and calls `implicitly_declare_fn`.
2. `implicitly_declare_fn` computes parameter lists, return type, deferred/noexcept info, deletedness, triviality, and constexpr status via `synthesized_method_walk`.
3. It builds the `FUNCTION_DECL`, sets C++ method flags, creates explicit parameters plus `this`, applies linkage/COMDAT/defaulted/deleted/constexpr state, and attaches the function to the class.
4. For explicit `= default`, `defaulted_late_check` compares the user declaration against the implicit signature and adjusts deletion/exception-spec state accordingly.

## Dependencies

- GCC front-end headers:
  - `cp-tree.h`, `decl.h`, `attribs.h` for C++ AST/decl/type and semantic utilities
  - `stringpool.h` for identifiers
  - `cgraph.h` and `varasm.h` for symbol/callgraph/section handling
  - `toplev.h`, `intl.h`, `common/common-target.h`, `target.h` for diagnostics and target hooks
- ABI/backend hooks:
  - `targetm.asm_out.generate_internal_label`
  - `TARGET_USE_LOCAL_THUNK_ALIAS_P`
  - named section and COMDAT handling
- Extensive dependence on the GCC `tree` representation and on C++ front-end global state such as `current_class_type`, `current_class_ref`, `processing_template_decl`, `cxx_dialect`, and `input_location`.

## Integration Points

- Class semantic analysis calls into this file to lazily declare implicit special members and later synthesize them when odr-used or otherwise required.
- Thunk creation integrates with class layout/vtable generation and backend callgraph emission.
- Type trait and concept-like viability queries reuse these routines so that `is_constructible`, `is_assignable`, `is_nothrow_convertible`, and related facilities reflect the same overload and accessibility rules as normal compilation.
- Defaulted comparison support ties this file to C++20 operator semantics and comparison category library types.
- Module support appears in the lazy-declaration path, where a previously lazy special member may instead be imported from a module and should not be rebuilt.

## Risks

- The file is highly stateful. Many routines rely on global front-end context (`current_class_type`, access-check mode, function-building phase), so incorrect call ordering can produce subtle semantic bugs.
- Thunk emission is ABI-critical. Small mistakes in offset scaling, alias handling, section placement, or COMDAT grouping can cause linker/runtime failures rather than clean front-end errors.
- `synthesized_method_walk` centralizes many language rules across C++11 through C++26-era behavior. Any standards-rule change can regress deletedness, constexpr, or noexcept deduction across multiple features at once.
- Trivial copy/assignment body generation performs representation-level copies for some layouts; layout or padding assumptions must stay aligned with class layout code.
- Defaulted comparison generation mixes semantic validation and body construction. Regressions here can surface as either silent deletion, wrong return type deduction, or malformed control flow for arrays and bases.
- Lazy implicit declaration plus module import behavior creates race-like semantic complexity: the code explicitly guards against rebuilding a member that became available indirectly during the walk.

## Test/Build Signals

- Strong build signal: the file includes numerous `gcc_assert`/`gcc_checking_assert` checks around thunk invariants, declaration state, aliasing, and completeness.
- Diagnostic paths are embedded directly in semantic routines, providing user-facing signals for:
  - invalid defaulted comparison forms
  - implicitly deleted special members
  - non-constexpr defaulted functions
  - signature mismatches for explicitly defaulted declarations
- Standards-version branching (`cxx_dialect`) is pervasive, so coverage needs to span multiple language modes, especially C++11 and C++20+.
- Useful regression targets inferred from the code:
  - multiple inheritance and covariant-return thunk emission
  - implicit/defaulted copy and move members with virtual bases, const/reference fields, anonymous aggregates, and default member initializers
  - defaulted `<=>` and `==` on classes with arrays, base classes, unions, and reference members
  - trait queries such as constructibility/assignability/noexcept convertibility matching actual overload resolution
