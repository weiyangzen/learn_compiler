# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-bir-visitor.h

## Purpose
This file provides the minimal visitor abstraction for BIR statements and RHS expressions. It enables phases such as fact collection to traverse heterogeneous BIR nodes without switching on expression kinds everywhere.

## Important APIs/Data Structures
- `Visitor` declares overloads for `Statement`, `InitializerExpr`, unary and binary `Operator`, `BorrowExpr`, `Assignment`, and `CallExpr`.
- `Visitable` is the common base with `accept_vis`.
- `VisitableImpl<BASE, T>` implements double dispatch by casting `*this` to the concrete type.

## Control Flow
- Concrete BIR node classes inherit from `VisitableImpl`.
- Consumers implement `Visitor` and receive the concrete node in `visit(...)`.
- Dispatch occurs through `accept_vis`, which forwards to the correct overload.

## Dependencies
- Purely internal to the BIR subsystem; it forward-declares the node classes and avoids heavier includes.
- Uses `std::forward` in the CRTP helper constructor.

## Integration Points
- `AbstractExpr` in `rust-bir.h` derives from `Visitable`.
- `FactCollector` implements `Visitor` and uses this interface to lower RHS expressions into Polonius facts.

## Risks
- The visitor surface is closed over a fixed set of node kinds. Adding new expression forms requires synchronized changes here and in every visitor implementation.
- No const-correct overload set for mutable traversal exists in this file.

## Test/Build Signals
- Compile-time interface mismatches are the main signal: new node types or missing overrides will fail to build.
- Runtime behavior is simple and exercised transitively by borrow-checker integration tests.
