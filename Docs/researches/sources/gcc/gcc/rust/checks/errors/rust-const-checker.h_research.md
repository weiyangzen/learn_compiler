# Research: sources/gcc/gcc/rust/checks/errors/rust-const-checker.h

## Purpose
Declares the `HIR::ConstChecker` whole-HIR visitor that validates constant-context rules and const generic defaults for Rust-GCC.

## Important APIs/data structures
- `class ConstChecker : public HIRFullVisitor` establishes this pass as a full HIR traversal rather than a selective/default visitor.
- Public API is minimal: constructor, `go(HIR::Crate&)`, and static helper `is_const_extern_fn(HIR::ExternalFunctionItem&)`.
- `check_function_call(HirId, location_t)` is the only private semantic helper exposed in the interface.
- `enum class ConstGenericCtx` models the item categories used when deciding whether default const generic expressions are legal.
- `StackedContexts<HirId> const_context` stores nested const scopes.
- The checker owns references to `Resolver2_0::NameResolutionContext` and `Analysis::Mappings`, signaling reliance on earlier name resolution and HIR mapping phases.
- The large list of `visit(...)` overrides shows the pass is expected to explicitly traverse or ignore nearly every HIR node kind.

## Control flow
The header implies a visitor-driven control-flow model:
- Clients construct `ConstChecker` and call `go` on a crate.
- The implementation must recursively dispatch through nearly all HIR node types.
- Enter/exit behavior around const-bearing nodes is mediated by `const_context`.
- Function-call checks and const-generic checks are the main semantic hooks inserted into an otherwise structural walk.

## Dependencies
- `rust-hir-visitor.h` for `HIRFullVisitor`.
- `rust-hir-type-check.h` for type-layer interactions used by the implementation.
- `rust-stacked-contexts.h` for nested context tracking.
- `rust-name-resolution-context.h` for definition lookup.

## Integration points
- Meant to plug into the HIR semantic analysis pipeline after HIR exists and name resolution/type context services are available.
- The static `is_const_extern_fn` helper is a small contract point with attribute handling for extern functions.
- The breadth of override coverage makes this class a central hook if future const checking needs to expand into additional node kinds.

## Risks
- The interface advertises exhaustive node coverage, which increases maintenance cost whenever HIR node kinds evolve.
- `ConstGenericCtx` is hard-coded; adding new item categories requires editing both declarations and implementation rule tables.
- The design depends on side tables (`Mappings`, resolver context) instead of purely local node data, so pass ordering is important.

## Test/build signals
- The header’s dependency set signals this pass should only compile once HIR visiting, type-check context access, and stacked-context utilities are stable.
- The exposed helper names suggest expected tests around extern const functions, const call legality, and default const generics across item kinds.
