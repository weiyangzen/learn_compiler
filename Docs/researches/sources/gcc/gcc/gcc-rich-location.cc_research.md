# Research: sources/gcc/gcc/gcc-rich-location.cc

## Purpose
`gcc-rich-location.cc` implements GCC-specific helpers on top of libcpp’s `rich_location` type, mainly to add source ranges and fix-it hints using GCC trees, locations, indentation heuristics, and diagnostic file-cache services.

## Important APIs/data structures
- `gcc_rich_location` is the concrete helper class declared in `gcc-rich-location.h`.
- Tree/location helpers include `EXPR_P`, `CAN_HAVE_RANGE_P`, `EXPR_LOCATION`, `TREE_CODE`, `IDENTIFIER_NODE`, and `IDENTIFIER_POINTER`.
- Formatting and source lookup use `diagnostics::file_cache`, `diagnostics::char_span`, `expand_location`, `line_map`, `linemap_lookup`, `linemap_position_for_line_and_column`, and `pretty_printer`.
- The implementation relies on global diagnostic state through `global_dc`.

## Control flow
- `add_expr` asserts a non-null tree and adds a non-caret source range when the expression can carry a range.
- `maybe_add_expr` conditionally delegates to `add_expr` only when the tree is an expression node.
- `add_fixit_misspelled_id` asserts that the suggested replacement is an identifier node and emits a replace fix-it with the identifier spelling.
- `blank_line_before_p` inspects the cached source line before a location and returns true only if all preceding columns on that line are whitespace.
- `use_new_line` checks whether formatted insertion is safe: the indent location must be known and not inside a macro expansion, the insertion point must appear on a blank-prefix line, and the insertion line itself must have an ordinary line map.
- `add_fixit_insert_formatted` chooses between inserting `content` inline or constructing an indented standalone line using a temporary pretty-printer and `add_fixit_insert_before`.

## Dependencies
- GCC core/tree/RTL headers: `rtl.h`, `tree-core.h`, `tree.h`, `print-tree.h`.
- Diagnostic infrastructure: `diagnostic-core.h`, `diagnostic.h`, `diagnostics/file-cache.h`, `cpplib.h`, `input.h`.
- Miscellaneous support types: `hash-set.h`, `vec.h`, `inchash.h`, `alias.h`, `symtab.h`, `intl.h`.

## Integration points
- Used by diagnostic-producing code that wants richer ranges or smarter fix-it hints expressed in terms of GCC trees and source locations.
- Delegates printing-policy-dependent nearby-location behavior to methods declared in the header but implemented elsewhere (`diagnostics/source-printing.cc`).
- Depends on the shared global diagnostic context `global_dc` and the global line table, so it integrates tightly with GCC’s existing diagnostic pipeline.

## Risks
- The formatting heuristic is source-text-sensitive and deliberately conservative around macro expansions; incorrect location metadata can cause poor or invalid fix-it placement.
- The code assumes columns are 1-based and that file-cache lookups succeed for source-backed locations; synthesized or remapped locations may not behave well.
- Because it works directly with source text, changes in line-map semantics or file-cache behavior could alter fix-it formatting without compilation failures.

## Test/build signals
- No local selftests are present in this file.
- Runtime signals are visible in diagnostics: highlighted ranges, misspelling replacements, and multi-line insertion fix-its should appear properly formatted.
- Successful compilation confirms the surrounding diagnostic and line-map APIs remain compatible.
