# Research: sources/gcc/gcc/rust/ast/rust-builtin-ast-nodes.h

## Purpose
`rust-builtin-ast-nodes.h` introduces AST node types that represent builtin macro expansions or frontend-special syntax more precisely than ordinary generic AST expressions. In this subset, it mainly models `format_args!()` and `offset_of!()` as dedicated expression nodes.

## Important APIs/Data Structures
`FormatArgumentKind` classifies formatting arguments as `Normal`, `Named`, or `Captured`, optionally storing an `Identifier`. `FormatArgument` pairs that classification with an owned `Expr`. `FormatArguments` is a small container wrapper over `std::vector<FormatArgument>`.

`FormatArgs` derives from `Expr` and stores a source location, `Fmt::Pieces` template decomposition, and `FormatArguments` payload. It overrides the standard expression hooks such as `accept_vis()`, `get_locus()`, `as_string()`, `mark_for_strip()`, outer-attribute accessors, and `clone_expr_impl()`.

`OffsetOf` is another `Expr` subclass storing an owned `Type`, a target field `Identifier`, source location, and strip marker. It exposes getters for both the type and field and implements the same expression protocol hooks as other AST nodes.

## Control Flow
This header mainly defines data representation, but it exposes the control hooks later passes use. Parser or macro-expansion code can construct `FormatArgs` instead of lowering `format_args!()` into ordinary nested syntax immediately. Visitor passes recognize the node through `Expr::Kind::FormatArgs`. The same applies to `OffsetOf`, which carries a structured type-plus-field payload until later lowering or analysis.

The strip-marking API on both nodes means the generic attribute/expansion pipeline can treat them like other expressions even though they are builtin-specific.

## Dependencies
The header depends on `rust-ast.h` for the base expression and attribute APIs, `rust-fmt.h` for `Fmt::Pieces`, plus `line-map.h`, `optional.h`, and `rust-system.h`. This indicates that `FormatArgs` is intentionally coupled to a format-string parsing subsystem rather than storing only raw tokens.

## Integration Points
`FormatArgs` integrates with parser or macro-expansion code that understands Rust’s formatting language and can populate `Fmt::Pieces` and argument lists. Later optimization or lowering passes can use this structured representation to fold literals, flatten nested formatting calls, or avoid generating overly generic code.

`OffsetOf` integrates with builtin macro handling that needs a typed field-selection representation. Both nodes also plug into the generic AST visitor infrastructure and the expression kind enum declared elsewhere.

## Risks
These nodes encode compiler-specific shortcuts for builtin behavior, so they can diverge from upstream Rust semantics if the frontend’s macro or formatting model changes. `FormatArgs` is especially sensitive because it stores a partially semantic representation instead of raw syntax; if `Fmt::Pieces` loses information, later stages may not be able to reconstruct precise diagnostics or expansion behavior.

`OffsetOf` also assumes a simple type-plus-field form. If Rust semantics around field projection or nested offsets expand, this representation may need to change.

## Test/Build Signals
Build success should include compilation of code paths that create and visit `Expr::Kind::FormatArgs` and `Expr::Kind::OffsetOf`. Better signals are frontend tests covering `format_args!` with named and captured arguments, literal folding opportunities, and `offset_of!` expressions that reach parsing, visiting, and lowering without losing source location data.

There are no tests in this header. Main structural signals are correct vtable hookups, copy/clone behavior, and integration with the `Expr` kind dispatch implemented in `rust-ast.cc`.
