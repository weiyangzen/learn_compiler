# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/rawPrinter.ml

## Purpose
This module is a debugging printer for `IL` expressions. Instead of rendering OCaml syntax, it converts expressions into an XML-like tree and prints that tree with aggressive newlines for diff-friendly inspection.

## Important APIs/Data Structures
- `type tree = Node of string * tree list` is the intermediate debug format.
- `expr`, `pat`, `branch`, `field`, and related helpers recursively translate `IL` nodes to `tree`.
- `print_tree` and `print_trees` serialize the tree with indentation and explicit open/close tags.
- The exported entry point is `expr : IL.expr -> unit` inside the functor.

## Control Flow
- Expression printing is two-phase: first build a structural `tree`, then print it.
- Each `IL.expr` constructor maps to a tag such as `let`, `match`, `record`, `app`, or `annot`; lists are handled via mapper helpers.
- `scheme` and `typ` are intentionally stubbed as `"omitted"`, so type-level debugging is shallow.
- Indentation is managed by mutable `indentation` and newline helpers similar to the main printer.

## Dependencies
- Opens `IL`.
- Refers to `Stretch.stretch_content` when dumping textual fragments.
- Uses standard `out_channel` output.

## Integration Points
- Useful when developers need a structurally faithful view of `IL` without reasoning about OCaml precedence or pretty-printing choices.
- Because the output is deterministic and verbose, it is suited for diffs or debugging backend transformations.

## Risks
- Type schemes and types are not rendered fully, which limits usefulness when bugs involve type annotation generation.
- The XML-like tags are hand-maintained; new `IL` constructors require explicit support or will be omitted.
- Mutable global indentation/line state makes the module non-reentrant per functor instance.

## Test/Build Signals
- The file is explicitly described as a debugging printer, not production code generation.
- Liberal newline use and stable tag output are strong signals that maintainers intended this for manual inspection and regression diffs.
