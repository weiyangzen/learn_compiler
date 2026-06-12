# Research: sources/gcc/gcc/rust/ast/rust-stmt.h

## Purpose
`rust-stmt.h` declares the Rust frontend’s statement AST nodes. The file is intentionally small and focused: it models empty statements, `let` statements, and expression statements, which is enough to cover the statement layer once items and expressions are handled elsewhere.

## Important APIs/data structures
- `EmptyStmt` represents a bare semicolon and tracks a `marked_for_strip` flag.
- `LetStmt` owns outer attributes, a bound `Pattern`, optional explicit `Type`, initializer `Expr`, optional `else` expression, and source location. It also exposes a public `Type *inferedType;` field for later semantic annotation.
- `ExprStmt` owns an `Expr`, remembers whether a semicolon followed it, and carries a public `std::vector<LetStmt *> locals;` side channel that can associate local bindings with the expression statement.
- All three derive from `Stmt`, implement `accept_vis(ASTVisitor&)`, and provide clone helpers through `clone_stmt_impl()`.

## Control flow
- Parsing creates one of the three statement node kinds and moves owned child nodes into place.
- `LetStmt` and `ExprStmt` implement deep-copy constructors and assignments that clone pattern/type/expression children when present.
- Strip behavior is local and structural: `EmptyStmt` flips a boolean, `LetStmt` nulls its pattern, and `ExprStmt` nulls its expression. `is_marked_for_strip()` then keys off those states.
- `ExprStmt::add_semicolon()` lets later phases record that an expression statement should be treated as semicolon-terminated, which matters for statement macros and block tail semantics.
- Accessor methods assert child presence before returning mutable references, making invalid stripped/error nodes unsafe to use without guards.

## Dependencies
- The header includes `optional.h`, `rust-ast.h`, `rust-path.h`, `rust-expr.h`, and `rust-system.h`.
- It depends on pattern, type, expression, attribute, and visitor declarations from the surrounding AST layer.
- `tl::optional<std::unique_ptr<Expr>>` is used specifically for `let ... else ...` support.

## Integration points
- Parser code uses `LetStmt` for local bindings and `ExprStmt` for all expression-bodied statements, including macro-expanded statements that may gain a semicolon later.
- Name/type analysis can write into `LetStmt::inferedType` and can use `ExprStmt::locals` to associate extracted locals with statement expressions.
- Pattern checking enters through the owned `Pattern` on `LetStmt`, tying statement analysis directly into the pattern subsystem.
- Visitor-based passes over blocks depend on these node types to separate declarations, pure expressions, and empty separators.

## Risks
- `inferedType` is a raw public pointer with no ownership semantics and a misspelled name; it is easy for later passes to leave it dangling or inconsistent.
- `locals` is also a public mutable side channel of raw pointers, which makes lifetime and aliasing assumptions implicit.
- `LetStmt` assignment checks `other.else_expr != nullptr` even though `else_expr` is an optional wrapper, so the code relies on the optional’s pointer-like comparison behavior instead of the clearer `has_value()` path used elsewhere.
- As in nearby AST headers, assignment operators clone into existing objects without broader invariant management beyond local null checks.

## Test/build signals
- The file is small enough that compile coverage is easy, but semantic regression tests still matter for `let-else`, trailing semicolons on macro statements, and strip behavior.
- Good tests should also cover copying/cloning statements with optional type and else branches.
- Debug assertions in getters will surface misuse in checked builds if passes access stripped or incomplete statements.
