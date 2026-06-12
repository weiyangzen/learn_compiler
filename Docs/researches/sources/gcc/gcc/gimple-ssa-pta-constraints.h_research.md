# Research: sources/gcc/gcc/gimple-ssa-pta-constraints.h

## Purpose

This header publishes the small public surface of the GIMPLE SSA points-to constraint builder. It gives the surrounding pointer-analysis code a stable namespace-level API for initializing the builder, generating constraints, and querying the `varinfo_t` objects created for trees and calls.

## Important APIs and Data Structures

- Namespace `pointer_analysis`: all declarations are scoped here and are intended to match the implementation in `gimple-ssa-pta-constraints.cc`.
- `lookup_vi_for_tree(tree)`: returns the existing `varinfo_t` for a `tree`, or `NULL` if the builder has not associated one.
- `lookup_call_use_vi(gcall *)` and `lookup_call_clobber_vi(gcall *)`: recover per-call summary variables used to model memory uses/clobbers for specific call sites.
- `get_fi_for_callee(gcall *)`: maps a call expression to the abstract function-info variable representing the callee.
- `init_constraint_builder()` and `delete_constraint_builder()`: lifecycle hooks for allocating and releasing the builder's global state.
- `intra_build_constraints()` and `ipa_build_constraints()`: the two top-level construction modes, one for a single current function and one for whole-program/interprocedural analysis.

## Control Flow

- Consumers are expected to call `init_constraint_builder()` before any lookup or constraint-building entry point.
- They then choose either `intra_build_constraints()` or `ipa_build_constraints()` depending on whether the analysis is local to `cfun` or summary-driven across functions and globals.
- During or after constraint building, clients can query object mappings through `lookup_vi_for_tree(...)` and the call-related accessors.
- `delete_constraint_builder()` is the teardown point that releases the maps, pool-allocated constraints, and fake declaration storage owned by the implementation.

## Dependencies

- The header depends on prior visibility of GCC internal types such as `tree`, `gcall`, and `varinfo_t`; it does not include the defining headers itself.
- It is tightly coupled to the pointer-analysis subsystem because all exported functions are meaningful only in the context of GCC's structalias data structures and global analysis state.

## Integration Points

- This header is included by other GCC pointer-analysis code that needs to construct or inspect the PTA constraint graph without depending on the implementation details of the `.cc` file.
- The lookup functions provide a narrow bridge from later analysis stages back to the builder's internal interning tables.
- The lifecycle functions make the builder act like a reusable subsystem rather than a pass object; callers control when its state is created and destroyed.

## Risks

- The API is intentionally thin and stateful. There is no explicit context object, so callers must obey the initialization/teardown discipline or risk using invalid global state.
- Because the header forward-declares behavior only through function signatures, mismatches between client assumptions and implementation details can surface as subtle analysis bugs rather than type errors.
- The lack of self-contained includes means the include order must already provide the necessary GCC internal types.

## Test/Build Signals

- Successful compilation is the first signal: any consumer missing prerequisite GCC type declarations will fail to compile.
- Runtime validation depends on the implementation's dump and solver behavior rather than anything in this header itself, since the header contains only declarations and no logic.
