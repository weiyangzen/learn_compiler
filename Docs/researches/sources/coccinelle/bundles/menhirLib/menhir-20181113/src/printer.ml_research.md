# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/printer.ml

## Purpose
This module pretty-prints Menhir’s internal `IL` representation as OCaml source. It supports output channels and buffers, optional line directives for source stretches, and printers for expressions, types, structures, and interfaces.

## Important APIs/Data Structures
- `PreliminaryMake` abstracts over output target operations plus `locate_stretches`.
- Key printer families include `exprk`/`exprlet` for expressions, `pat*` for patterns, `typ*` and `scheme` for types, and `structure_item`/`interface_item` for top-level items.
- Exported instantiations are `Make`, `MakeBuffered`, `print_expr`, and `string_of_expr`.
- Internal `subset` values encode precedence/parenthesization constraints for expressions.

## Control Flow
- Printing is recursive descent over `IL` variants, with `exprk` selecting whether parentheses are needed based on the target subset.
- `stretch` emits raw or transformed source fragments and optionally surrounds them with `# line "file"` directives to preserve origin information for type errors and `assert` failures.
- Top-level printers insert blank lines and indentation in a consistent style, using `structure`/`interface` composition.
- `program`, `interface`, and `expr` flush after printing, making the functor instances directly usable for file emission.

## Dependencies
- Opens `Stdcompat` and `IL`.
- Uses `Settings.comment` to decide whether comment nodes survive in output.
- Reads `Stretch` and `LineCount` information when printing textual source fragments.
- Uses standard `Printf`, `Buffer`, and channel output operations.

## Integration Points
- Code-generation backends build `IL` and then hand it to this printer to obtain `.ml` or `.mli` text.
- `locate_stretches` links generated OCaml back to the source `.mly`, improving user-facing diagnostics.
- Buffer-based printing supports stringification and debug output without filesystem writes.

## Risks
- Parenthesization logic is encoded manually via `subset`; adding new `IL.expr` variants requires careful updates or output precedence bugs can appear.
- Comments and raw textual stretches can materially change output readability and source locations.
- Several places intentionally drop richer type-scheme information because current OCaml syntax cannot express it directly.

## Test/Build Signals
- The file contains detailed comments about newline accounting and line directives, showing it is part of the build/user-diagnostics path.
- Reusable buffered and channel printers suggest both production code generation and debugging rely on the same implementation.
- Assertions guard impossible AST shapes such as empty tuple or empty branch lists.
