# Research: sources/gcc/gcc/rust/backend/rust-compile-item.h

## Purpose
This header declares `CompileItem`, the main HIR item visitor that lowers top-level Rust items into backend declarations, constants, or type materializations.

## Important APIs/Data Structures
- `CompileItem::compile(HIR::Item*, Context*, TyTy::BaseType*, location_t)` is the public entrypoint.
- The visitor handles statics, constants, functions, impl blocks, extern blocks, modules, tuple structs, enums, unions, and structs.
- It stores an optional `concrete` type for monomorphized/generic contexts and returns the resulting backend `reference`.

## Control Flow
- Callers instantiate the visitor through the static `compile()` wrapper.
- Each `visit()` method either lowers the item directly or delegates to a more specialized helper such as impl-item or extern-item compilation.
- The visitor returns `reference`, often an address expression for callable items or a direct declaration/value for data items.

## Dependencies
- Inherits from `HIRCompileBase` and `HIR::HIRStmtVisitor`.
- Depends on HIR item classes, TyTy types, backend trees, and compile context support.

## Integration Points
- This is the main entrypoint for lowering modules and root items from HIR into the backend.
- Function/method resolution paths also reuse it when compiling referenced items on demand.

## Risks
- Generic item handling depends on correct `concrete` instantiations supplied by callers.
- Only a subset of HIR statement-visitor methods are meaningful here; many are intentionally no-ops.

## Test/Build Signals
- Item lowering issues generally appear early because most later expression/method code depends on these declarations being present.
- Many failures are expected to surface through the implementation’s diagnostics or assertions rather than the header itself.
