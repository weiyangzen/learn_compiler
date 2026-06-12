# Research: sources/gcc/gcc/rust/expand/rust-derive-cmp-common.h

## Purpose
Defines shared data structures for derive implementations that compare two values field-by-field. It centralizes the representation of `self`/`other` expression pairs and declares a reusable enum match-case builder.

## Important APIs/Data Structures
- `struct SelfOther`: owns one expression from `self` and the corresponding expression from `other`.
- `SelfOther::index/indexes` and `field/fields`: convenience constructors for tuple and struct members.
- `class EnumMatchBuilder`: configurable builder for enum match cases over `(self, other)`.
- `ExprFn`: callback type returning the expression for a generated match arm.
- Constructor parameters `enum_path`, `variant_path`, `fn`, and `builder`: identify the target variant and the logic injected into the produced arm.

## Control Flow
Clients first gather member pairs with `SelfOther`, then pass a lambda into `EnumMatchBuilder`. The header makes the sequence explicit: call `tuple()` or `strukt()` on a variant, receive a `MatchCase`, and insert it into a larger `match` expression.

## Dependencies
- Includes `rust-ast.h`, `rust-ast-builder.h`, `rust-item.h`, and `rust-path.h`.
- Depends on concrete AST concepts such as `Expr`, `MatchCase`, `TupleField`, `StructField`, and `EnumItem`.

## Integration Points
- Consumed by `rust-derive-partial-eq.h` and `rust-derive-ord.h`.
- Serves as the interface layer between generic field-pair extraction and derive-specific comparison logic.

## Risks
- The API encodes only tuple and struct variants; identifier/discriminant-only enum variants must be handled by callers separately.
- It passes a `Builder&` and string references into the builder object, so misuse of object lifetime would be dangerous even though current derive call sites appear stack-local and immediate.

## Test/Build Signals
No standalone tests are declared here. Integration success is signaled by the correctness of generated enum `match` arms in the derive consumers and by the absence of AST-shape assertions downstream.
