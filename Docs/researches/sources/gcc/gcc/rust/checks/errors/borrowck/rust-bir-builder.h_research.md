# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-bir-builder.h

## Purpose
- Declares the top-level builder that lowers a Rust HIR function into a complete BIR `Function`.
- Coordinates lifetime/free-region setup, argument handling, return-place creation, body lowering, and region-to-HIR lifetime mapping.

## Important APIs/Data Structures
- `Builder` inherits from `AbstractBuilder`.
- `build(HIR::Function&)` is the main entry point and returns a fully assembled `BIR::Function`.
- `universal_region_bounds` stores constraints between free regions derived from function lifetime parameters.
- Helper methods `handle_lifetime_params`, `handle_lifetime_param_constraints`, `handle_return`, `handle_param`, `handle_body`, and `map_region_to_hir` encapsulate the major setup phases.

## Control Flow
- `build()` logs the function name, looks up the function type, initializes lifetime parameters and constraints, creates the return place, processes each parameter, lowers the body, maps free regions back to HIR lifetime parameters, and then moves the finished `BuilderContext` state into a `Function`.
- Parameter lowering avoids unnecessary temporaries for simple identifier bindings, but delegates to `PatternBindingBuilder` for destructuring parameters.
- Body lowering delegates to `ExprStmtBuilder`, then synthesizes a unit return assignment and terminal `return` statement when necessary.

## Dependencies
- Includes `rust-bir-builder-internal.h`, `rust-bir-builder-pattern.h`, and `rust-bir-builder-expr-stmt.h`.
- Uses `TyTy::FnType`, region constraints from the type system, and `Resolver::TypeCheckContext` variance analysis queries.

## Integration Points
- This is the entry point into the borrow-check lowering stage for each function.
- Its output `Function` is later dumped by `rust-bir-dump.cc` and transformed into Polonius facts by downstream analysis.
- Region setup here determines the universe of free regions that the borrow checker can reason about for the function.

## Risks
- Incorrect region binding at parameter or return sites would poison all later borrow reasoning.
- `map_region_to_hir` assumes the ordering of lifetime generic parameters matches `fn_free_regions`; if that invariant changes, diagnostics could point at the wrong lifetime parameter.
- The TODO on type-region constraints shows that region-constraint handling is not yet complete.

## Test/Build Signals
- The file contains targeted `rust_debug` logging around function and region setup, which is useful for integration debugging.
- Compile success against the HIR function/type APIs is the first signal that the top-level lowering contract still matches the rest of the front end.
