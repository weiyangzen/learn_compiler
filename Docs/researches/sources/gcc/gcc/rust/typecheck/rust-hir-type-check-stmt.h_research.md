# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-stmt.h

## Purpose
`rust-hir-type-check-stmt.h` declares `TypeCheckStmt`, the visitor responsible for statement-level type checking in Rust HIR blocks.

## Important APIs/Data Structures
- `TypeCheckStmt::Resolve(HIR::Stmt&)` is the single public entry point.
- The visitor supports expression statements, empty statements, let statements, extern blocks, constant items, item-like declarations, and type paths appearing in statement position.
- Several node kinds are explicitly no-ops, including `ExternCrate`, `UseDeclaration`, and enum-item variants that are handled elsewhere.
- `infered` stores the current statement result.

## Control Flow
The header shows `TypeCheckStmt` as a delegating visitor rather than a deep semantic engine. Most nontrivial statement forms are expected to call into `TypeCheckExpr`, `TypeCheckPattern`, `TypeCheckItem`, `TypeCheckType`, or extern-item resolution. The private constructor initializes `infered` to `nullptr`, so every meaningful visitor path must set it before returning.

## Dependencies
- Shared type-check services from `TypeCheckBase`.
- Statement visitor interfaces from `rust-hir-visitor.h`.

## Integration Points
Block-expression and function-body code use this API to type statements in sequence. Because it can visit both value statements and nested item declarations, it bridges block-local execution typing with item registration in the global type-check context.

## Risks
- The mixed surface of executable statements and item declarations makes ordering important; a misuse of the visitor outside block semantics could yield confusing results.
- The unreachable `TypePathSegmentFunction` override indicates the visitor interface is broader than the intended semantic domain.
- No-op enum-item visitors rely on external guarantees that enum internals were already resolved by a different pass.

## Test/Build Signals
The comments in the header explicitly document which cases are delegated elsewhere, which is useful for debugging missing coverage. The shape of the visitor strongly suggests block/type-check tests will exercise it transitively rather than through dedicated direct unit tests.
