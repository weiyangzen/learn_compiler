# Research: sources/coccinelle/bundles/pcre2/pcre2-ocaml/examples/cloc.ml

## Purpose
Example filter that removes C-style block comments and compresses blank-line runs using PCRE2 substitutions.

## Important APIs/Data Structures
- `read_whole_channel` buffers all stdin content.
- Uses `Pcre2.qreplace` and `Pcre2.qreplace_first` with regex patterns and literal templates.

## Control Flow
The program reads stdin into a string, strips `/* ... */` blocks, removes leading whitespace/newlines, collapses blank-line clusters, and prints the transformed text.

## Dependencies
Depends on the `Pcre2` convenience replacement functions and standard buffer/IO modules.

## Integration Points
Shows simple whole-document substitution workflows with literal replacements rather than substring callbacks.

## Risks
The comment regex is heuristic and not a real C parser, so nested comments or string-literal edge cases are not handled. Reading the whole channel at once trades simplicity for memory use.

## Test/Build Signals
No assertions are present. Validation is by running the tool on sample input and inspecting the transformed output.
