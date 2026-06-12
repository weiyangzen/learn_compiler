# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-bir.h

## Purpose
This header defines the core borrow-checker IR used for one function or closure body. It supplies the control-flow graph, statements, expression node types, and function-level metadata consumed by later borrow-checking stages.

## Important APIs/Data Structures
- `BasicBlockId`, `BasicBlock`, and `BasicBlocks` model CFG structure.
- `Function` aggregates `PlaceDB`, argument places, basic blocks, universal regions, region bounds, HIR lifetime mappings, and function location.
- `Statement` encodes assignments, control-flow terminators, storage lifetime events, type ascriptions, and fake reads.
- `AbstractExpr` and concrete subclasses (`InitializerExpr`, `Operator`, `BorrowExpr`, `Assignment`, `CallExpr`) represent assignment RHS forms.

## Control Flow
- BIR programs are organized as basic blocks with ordered `statements` and successor block IDs.
- `Statement::make_*` static constructors shape statements at build time.
- `BasicBlock::is_terminated()` treats `goto`, `return`, `switch`, and call-producing assignments as terminators.
- Expression dispatch is delegated to the visitor machinery from `rust-bir-visitor.h`.

## Dependencies
- Pulls in `rust-bir-place.h`, `rust-bir-visitor.h`, Polonius FFI types, and variance analysis.
- Stores raw `TyTy::BaseType*` and HIR lifetime pointers rather than copying semantic types.

## Integration Points
- Produced by the BIR builder and dumped by `rust-bir-dump`.
- Consumed by `FactCollector`, diagnostics, and the borrow-checker driver.
- `region_hir_map` is specifically for mapping Polonius subset errors back to HIR lifetimes.

## Risks
- Comments note incomplete source-location coverage for some statement kinds.
- `CallExpr` is encoded as an assignment RHS but is treated specially as a block terminator.
- The API uses raw pointers and assumes builder/type-checker lifetime guarantees.

## Test/Build Signals
- Structural correctness is checked indirectly by dump output, fact collection, and later diagnostics.
- Assertions in consumers rely on block/statement indices here being consistent with encoded Polonius points.
