# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-bir-dump.cc

## Purpose
- Implements textual dumping of BIR in a format intentionally similar to rustc MIR.
- Provides a debugging and comparison tool for validating BIR lowering, CFG structure, lifetimes, and borrow-related operations before fact collection.

## Important APIs/Data Structures
- `get_tyty_name` formats type names from `TyTy::BaseType`.
- `print_comma_separated` is a generic stream helper used across the dumper.
- `renumber_places` and `simplify_cfg` are normalization helpers for cleaner output.
- `Dump::go` prints the function header, locals, and basic blocks.
- Visitor overrides render `Statement`, `BorrowExpr`, `InitializerExpr`, `CallExpr`, `Operator<1>`, `Operator<2>`, `Assignment`, and place projections.

## Control Flow
- `go()` initializes block and place maps, optionally folds trivial CFG blocks, prints the signature and scopes, then iterates through basic blocks and statements while skipping folded or empty dead blocks.
- `visit(const Statement&)` switches on the statement kind and emits textual MIR-like syntax, marking whether the current block is terminated.
- Place rendering recursively descends through deref, field, and index projections.
- Scope dumping recursively prints local declarations and region annotations.

## Dependencies
- Includes `rust-system.h`, `rust-bir-dump.h`, and `rust-diagnostics.h`.
- Relies on BIR core types such as `Function`, `Statement`, `BasicBlock`, `PlaceDB`, and visitor interfaces.

## Integration Points
- Consumes the `Function` produced by the BIR builders in this subset.
- Mirrors the expression kinds emitted by the lowering code, so it is a natural diagnostic companion during borrow-check development.
- CFG simplification can make output easier to compare with rustc MIR without mutating the underlying BIR.

## Risks
- `simplify_cfg` can detect infinite goto-only loops and deliberately abandon folding, which signals a real risk of pathological CFG generation upstream.
- Place renumbering is present but disabled, so output may preserve internal gaps that differ from rustc-style numbering.
- The textual output is only as accurate as the dumper's interpretation of BIR semantics; dump drift can mislead debugging even if analysis remains correct.

## Test/Build Signals
- Rich textual output is itself a test/build signal because developers can diff BIR dumps against expectations.
- Defensive diagnostics in `simplify_cfg` and `rust_internal_error_at` for unknown statement kinds help catch IR corruption early.
- The file compiles only if all currently supported BIR expression/statement kinds are still wired through the visitor API.
