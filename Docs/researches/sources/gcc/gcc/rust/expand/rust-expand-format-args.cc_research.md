# Research: sources/gcc/gcc/rust/expand/rust-expand-format-args.cc

## Purpose
Lowers parsed `AST::FormatArgs` nodes into the concrete AST call that constructs `core::fmt::Arguments` for formatting machinery.

## Important APIs/Data Structures
- `format_arg(builder, to_format, trait)`: wraps one argument as `core::fmt::ArgumentV1::new(arg, Trait::fmt)`.
- `get_trait_name(ffi::FormatSpec)`: maps parsed format specifiers to formatter traits like `Display`, `Debug`, `LowerHex`, etc.
- `expand_format_args(AST::FormatArgs&, tokens)`: main lowering routine returning an `AST::Fragment`.
- Uses `Fmt::Pieces` / `ffi::Piece` data previously parsed from the format string.

## Control Flow
`expand_format_args` iterates over template pieces. String pieces become literal strings in the static pieces array. `NextArgument` pieces inspect the parsed position; implicit positions are implemented by indexing into `fmt.get_arguments()`, while named and explicit positions currently emit `rust_sorry_at`. It then builds two arrays, `pieces` and `args`, and emits `core::fmt::Arguments::new_v1(&pieces, &args)` as the final expression fragment, preserving the original token stream.

## Dependencies
- `rust-expand-format-args.h`, `rust-ast-fragment.h`, `rust-ast.h`, `rust-builtin-ast-nodes.h`, `rust-ast-builder.h`, `rust-diagnostics.h`, `rust-expr.h`, `rust-fmt.h`, `rust-path.h`, `rust-system.h`, `rust-token.h`.

## Integration Points
- Called from `MacroBuiltin::format_args_handler` after the macro parser constructs an `AST::FormatArgs`.
- Produces an expression fragment consumable by later expansion/lowering stages as if the macro had expanded directly to the constructor call.

## Risks
- Only implicitly positioned arguments are implemented; named or explicitly numbered positions still trigger `rust_sorry_at`.
- `get_trait_name` assumes every specifier is present in the lookup table and calls `rust_unreachable()` otherwise.
- The implementation asserts that format arguments are of `Normal` kind, so other argument kinds would currently break invariants.

## Test/Build Signals
- User-visible `rust_sorry_at` for unsupported position specifiers.
- `rust_unreachable()` on unknown format traits is a strong internal failure signal.
- Successful builds should show a final AST fragment rooted at `core::fmt::Arguments::new_v1`.
