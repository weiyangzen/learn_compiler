# Research: sources/gcc/gcc/cp/cp-ubsan.cc

## Purpose

`cp-ubsan.cc` is the C++ frontend's UndefinedBehaviorSanitizer bridge for vptr-sensitive checks. It injects sanitizer trees for polymorphic member calls, member accesses, downcasts, and virtual-base casts, and it also clears vtable pointers during construction so premature virtual dispatch faults are reported as UB instead of crashing unpredictably.

## Important APIs/Data Structures

- `cp_ubsan_maybe_instrument_member_call(tree stmt)`: rewrites calls so the implicit object argument or `OBJ_TYPE_REF` expression is checked before virtual/member dispatch.
- `cp_ubsan_instrument_member_accesses(tree *t_p)`: walks a GENERIC subtree and instruments eligible `COMPONENT_REF` member accesses.
- `cp_ubsan_maybe_instrument_downcast(location_t, tree type, tree intype, tree op)`: emits a vptr check for derived-to-base/base-to-derived downcast scenarios when the destination is properly derived.
- `cp_ubsan_maybe_instrument_cast_to_vbase(location_t, tree type, tree op)`: instruments casts that target virtual bases.
- `cp_ubsan_maybe_initialize_vtbl_ptrs(tree addr)`: emits constructor-time stores that null out vptr fields across base subobjects.
- `cp_ubsan_instrument_vptr(...)`: central helper that builds the `IFN_UBSAN_VPTR` internal call, computes the mangled-type hash, fetches RTTI via `get_tinfo_decl`, and preserves operand evaluation with `save_expr`.
- `cp_ubsan_check_member_access_data`: walk state carrying a visited-set and an `is_addr` mode flag so the member-access walker can distinguish true field reads from mere address-taking.

## Control Flow

The file has one gating predicate, `cp_ubsan_instrument_vptr_p`, that disables all instrumentation unless RTTI is available, `-fsanitize=vptr` is enabled, traps are not requested for that sanitizer, a current function exists, and the relevant type is a polymorphic class with vtables.

For call instrumentation, `cp_ubsan_maybe_instrument_member_call` inspects the call shape first. Virtual calls sanitize the `OBJ_TYPE_REF` object path and splice the check in with a compound expression so later optimized `OBJ_TYPE_REF_EXPR` trees still evaluate safely. Non-virtual calls sanitize the first argument interpreted as `this`.

For member-access instrumentation, `cp_ubsan_instrument_member_accesses` launches `cp_walk_tree` over GENERIC. The recursive helper tracks when the current subtree is under `ADDR_EXPR` or handled-component address formation; only real field accesses trigger `cp_ubsan_maybe_instrument_member_access`. When a `COMPONENT_REF` is instrumented, its base object is replaced with an indirect reference to the checked pointer.

For cast instrumentation, the exported helpers are thin wrappers around the common vptr instrumentation routine. They first verify pointer/reference/class-shape preconditions, then pick the correct `ubsan_null_ckind` discriminator for member call, member access, downcast pointer, downcast reference, or cast-to-vbase.

For constructor hardening, `cp_ubsan_maybe_initialize_vtbl_ptrs` walks `TYPE_BINFO` with `dfs_walk_once`. `cp_ubsan_dfs_initialize_vtbl_ptrs` skips classes without vptrs, computes per-base pointer adjustments with `build_base_path`, finds the vptr field via `build_vfield_ref`, stores zero into it, and wraps virtual-base stores in `build_if_in_charge` when only the most-derived constructor should touch them.

## Dependencies

- Depends on `cp-tree.h` for C++ tree predicates, base-info traversal, vfield access, and expression builders.
- Uses `ubsan.h` for sanitizer enums and the `IFN_UBSAN_VPTR` internal function contract.
- Uses `stringpool.h` hashing helpers plus `mangle_type_string` to derive a stable runtime type identifier payload.
- Uses `attribs.h` and generic warning utilities to suppress spurious diagnostics on compiler-generated null comparisons.
- Uses `asan.h` only indirectly through shared sanitizer/frontend interfaces included by this layer.

## Integration Points

- Called from C++ semantic and lowering paths that build member calls, member accesses, conversions, and constructor initialization code.
- Produces frontend trees that later genericization/gimplification must preserve as runtime sanitizer checks.
- Relies on RTTI metadata produced elsewhere in the C++ frontend through `get_tinfo_decl`.
- Constructor-time vptr clearing integrates with base-initializer state via `in_base_initializer`, so it participates in object construction ordering rather than acting as a late middle-end pass.

## Risks

- The logic is tightly coupled to GCC tree shapes such as `OBJ_TYPE_REF`, `COMPONENT_REF`, and handled-component address patterns; if earlier phases canonicalize those shapes differently, instrumentation can silently miss cases.
- Vptr checks depend on RTTI and mangling consistency. Any mismatch between compile-time type hashing and runtime metadata interpretation would surface as false positives or missed diagnostics.
- The member-access walker deliberately avoids address-taken components; mistakes in `is_addr` bookkeeping would either over-instrument harmless address formation or under-instrument real dereferences.
- Constructor vptr nulling mutates emitted initialization statements. Incorrect base traversal or `build_if_in_charge` handling could break construction semantics for virtual bases.

## Test/Build Signals

- The feature is controlled by `flag_rtti`, `sanitize_flags_p(SANITIZE_VPTR)`, and `flag_sanitize_trap`, so compile-only coverage needs sanitizer-flag matrix tests.
- The file contains distinct paths for virtual calls, non-virtual member calls, member access, downcast pointer/reference, cast-to-vbase, and constructor initialization; those are the natural regression buckets.
- Warning suppression around generated null checks indicates diagnostic tests matter in addition to runtime sanitizer behavior.
- The constructor path emits explicit stores into vptr fields, so tests that validate early virtual-call failures during object construction are particularly relevant.
