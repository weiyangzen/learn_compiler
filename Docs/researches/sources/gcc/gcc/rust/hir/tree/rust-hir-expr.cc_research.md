# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-expr.cc

## Purpose
Implements the concrete behavior of the Rust HIR expression tree: constructors, copy/assignment semantics, clone support, metadata wrappers, and a small number of string/visitor helpers. The file is the ownership and value-semantics backbone behind HIR expressions produced by lowering.

## Important APIs/Data Structures
- Base implementation:
  - `Expr::Expr(...)`
  - `ExprWithoutBlock::ExprWithoutBlock(...)`
  - `ExprWithBlock::ExprWithBlock(...)`
- Extensive concrete node constructors and copy/assignment operators for:
  - operator expressions, arrays, tuples, structs, calls, field access, closures;
  - blocks, loops, `if`, `match`, async/await, range, return/break/continue;
  - inline assembly support and `OffsetOf`.
- Helper/value types implemented here:
  - `LoopLabel`
  - `ClosureParam`
  - `StructBase`
  - `MatchArm`
  - `MatchCase`
  - `OperatorExprMeta`
  - nested inline-asm operand variants (`In`, `Out`, `InOut`, `SplitInOut`, `Sym`, `Label`)
- Nearly every owning field is represented with `std::unique_ptr`, and copy operations reconstruct deep copies through `clone_expr()`, `clone_type()`, `clone_pattern()`, or `clone_stmt()`.

## Control Flow
- Construction is mostly straightforward move-initialization of owned child nodes and metadata.
- Copy construction/assignment is where the file carries most logic:
  - deep-copy children from `unique_ptr` members using clone APIs;
  - preserve mapping, locus, attrs, and discriminator enums;
  - for container members, reserve and push cloned child nodes.
- Several classes guard nullable children before cloning, especially optional return expressions, break expressions, block tails, and guard expressions.
- `MatchExpr`, `ClosureExpr`, and some struct-expression types rely partly on copying value containers whose own copy operations recurse into owned members.
- `OperatorExprMeta` extracts mapping/locus slices from existing expression nodes, effectively building a normalized metadata view for operator-related later stages.
- At file end, `OffsetOf` overrides `clone_expr_without_block_impl`, `to_string()`, and both visitor entry points, showing how concrete expression nodes complete the abstract base contract.

## Dependencies
- Includes `rust-hir-expr.h` as the primary declaration header.
- Uses `rust-hir-map.h` for mapping objects, `optional.h` for `tl::optional`, `rust-operators.h` for operator categories, and `rust-hir-stmt.h` for block-statement ownership.

## Integration Points
- This is the runtime implementation behind the expression abstractions declared in `rust-hir-expr-abstract.h` and the concrete node declarations in `rust-hir-expr.h`.
- Lowering code constructs these nodes directly throughout `rust-ast-lower.cc` and expression-specific lowerers.
- The HIR dumper and analysis visitors depend on the clone/visitor contracts implemented here to traverse or duplicate expressions safely.
- `OperatorExprMeta` likely supports backend or semantic code that needs consistent access to left/right operand mappings regardless of the exact operator node kind.

## Risks
- The file is large and manually implements many copy/assignment operators, which is error-prone.
- There are visible correctness hazards:
  - `StructBase::StructBase(const StructBase&)` calls `other.base_struct->clone_expr()` but does not assign the result, suggesting a lost clone.
  - several assignment operators append to vectors after `reserve(...)` without clearing existing contents first, which can duplicate elements on repeated assignment.
  - `BlockExpr::operator=` sets `start_locus = other.end_locus`, which looks suspicious and may be a typo.
  - some copy constructors initialize from members before null checks or use mixed guarding styles, increasing maintenance risk.
- Because mappings are copied as ordinary values, duplicated expression trees may retain source identities that downstream code must treat carefully.
- The heavy reliance on custom clone functions means any newly added child pointer field can silently produce shallow-copy bugs if not wired into copy operations.

## Test/Build Signals
- This file is an ideal target for deep-copy regression tests: copy construction and repeated assignment should preserve shape without aliasing or duplication.
- Runtime assertions (`rust_assert`) in inline-asm and anon-const constructors signal required non-null invariants for certain node kinds.
- Visitor behavior can be validated through dumping or expression-focused passes, especially for nodes like `OffsetOf` that provide explicit overrides here.
- Build success alone is weak assurance because many of the risks are semantic copy bugs rather than type errors; targeted unit/integration tests around cloning are important.
