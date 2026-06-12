# Research: sources/gcc/gcc/rust/checks/errors/rust-unsafe-checker.cc

## Purpose
Implements HIR validation for operations that require an unsafe function or unsafe block, including mutable/external statics, unsafe functions/methods, extern calls, `#[target_feature]` calls, union field access, inline assembly, and some unsafe impl attributes.

## Important APIs/data structures
- `UnsafeChecker::go(HIR::Crate&)` drives a whole-crate pass.
- `StackedContexts<HirId> unsafe_context` tracks whether traversal is inside an `unsafe fn` or `UnsafeBlockExpr`.
- `check_use_of_static`, `check_function_call`, and `check_function_attr` are the main semantic gates.
- File-local helpers `check_static_mut`, `check_extern_static`, `check_unsafe_call`, `is_safe_intrinsic`, `check_extern_call`, and `check_target_attr` implement finer-grained policy.
- `Resolver::TypeCheckContext`, immutable name-resolution context, and `Analysis::Mappings` are the core side tables for identifying called/used entities and receiver types.

## Control flow
The pass starts as a structural HIR visitor and inserts checks at a few key expressions:
- `visit(PathInExpression)` resolves the referenced definition and, outside unsafe contexts, checks whether it is a mutable static or extern static.
- `visit(CallExpr)` resolves the callee definition and, outside unsafe contexts, applies three checks in order: unsafe function, extern function, and `#[target_feature]` attribute; it then traverses arguments.
- `visit(MethodCallExpr)` obtains the method type from type context, maps the `FnType` reference back to an impl item, and rejects unsafe methods outside unsafe contexts.
- `visit(FieldAccessExpr)` always visits the receiver, then outside unsafe contexts rejects access to union fields by inspecting the receiver ADT kind.
- `visit(UnsafeBlockExpr)` and `visit(Function&)` push/pop `unsafe_context` for unsafe blocks and unsafe functions respectively.
- `visit(InlineAsm)` and `visit(LlvmInlineAsm)` unconditionally error outside unsafe contexts.
- `visit(ImplBlock&)` checks generic-parameter attributes for `may_dangle` and requires `unsafe impl` when present.
- Most other visitors recurse structurally or no-op.

## Dependencies
- HIR nodes for expressions, statements, items, and extern blocks.
- Attribute and intrinsic name constants from `rust-attribute-values.h` and `rust-intrinsic-values.h`.
- Type-check context for method resolution and receiver-type analysis.
- Mappings and immutable resolver for path/call resolution.
- Diagnostics helpers and `ErrorCode::E0133`, `ErrorCode::E0569`.

## Integration points
- Depends on completed name resolution and type checking.
- Shares visitor structure with other HIR semantic passes in `checks/errors`.
- The extern-call logic integrates with HIR extern block metadata, including ABI classification.
- Safe intrinsic exceptions link semantic unsafe checking to the compiler’s intrinsic-name table.

## Risks
- `visit(MatchExpr)` only visits scrutinee and arm expressions, not guard expressions or patterns; unsafe operations inside guards would be skipped here.
- Async/await visitors are TODO stubs.
- Method-call checking uses a `FnType` ref-to-impl-item lookup and carries a FIXME that a def-id based lookup would be better.
- `TypeAlias`, unsafe traits, unions as items, and several other node kinds are explicitly left unimplemented or ignored.
- `check_extern_call` treats any ABI-tagged extern block as unsafe except a hard-coded safe intrinsic allowlist; drift in ABI semantics or intrinsic tables would affect correctness.

## Test/build signals
- Stable diagnostics include `E0133` messages for unsafe calls/inline asm and the `may_dangle` `E0569` message.
- Good regression cases include unsafe methods, extern `"C"` and intrinsic calls, mutable statics, extern statics, union field reads, `#[target_feature]` callees, and `unsafe impl` generic attributes.
- The hard-coded safe intrinsic set is a direct build signal: adding/removing intrinsics should require semantic tests here.
