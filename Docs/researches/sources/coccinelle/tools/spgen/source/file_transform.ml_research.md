# Research: sources/coccinelle/tools/spgen/source/file_transform.ml

## Purpose
Streams the original `.cocci` file while rewriting rule declarations for generated patch/context output, adding preface/virtuals, and optionally skipping original rules in context mode.

## Important APIs/Data Structures
- Stateful line counter `line_number`
- Regex helpers like `match_full`, `match_part`, `match_rule_end`
- Patch-specific functions `print_patch_decl`, `print_rule_patch`, `print_patch`
- Context-specific functions `skip_named_rule`, `skip_nameless_rule`, `print_context`
- Entry point `print`

## Control Flow
The module opens the source file, prints the generated preface and virtual rules, then either rewrites matching rule declarations in place for patch mode or skips original rules entirely for context mode before printing the file remainder.

## Dependencies
Uses `Ast0_cocci`, `Str`, `Globals`, and `Rule_header`.

## Integration Points
`Spgen.run` relies on this module to preserve most of the original file while only changing rule headers/names/dependencies in the correct places.

## Risks
It is intentionally regex-based and comment/whitespace fragile. The file itself documents edge cases such as `@` inside comments and multi-line rule declarations.

## Test/Build Signals
Regression tests compare final generated files, so this module’s correctness is heavily represented in `spgen_test.ml`.
