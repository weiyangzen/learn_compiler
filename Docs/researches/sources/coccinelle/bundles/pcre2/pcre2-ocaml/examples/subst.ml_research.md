# Research: sources/coccinelle/bundles/pcre2/pcre2-ocaml/examples/subst.ml

## Purpose
Command-line substitution filter showing both regex-aware and literal replacement modes in the PCRE2 binding.

## Important APIs/Data Structures
- `parse_args` handles flags `-q`, `-f`, `-i`, and `-ofs`.
- Chooses among `replace`, `qreplace`, `replace_first`, and `qreplace_first`.
- Streams stdin with `foreach_line`.

## Control Flow
Argument parsing compiles the regexp and selects one substitution strategy function. The program then transforms each input line and prints the result, falling back to the original line on `Invalid_argument`.

## Dependencies
Depends on `Pcre2`, `Arg`, and line-based IO.

## Integration Points
Demonstrates the difference between literal templates and Perl-style substitution strings, plus first-match-only and case-insensitive variants.

## Risks
The `Invalid_argument` catch is broad and silently preserves the line, which can hide malformed substitution scenarios. Line-based processing means substitutions never cross newline boundaries unless input is pre-segmented accordingly.

## Test/Build Signals
Validation is by running the utility with representative patterns/substitutions and checking line-by-line output.
