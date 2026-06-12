# Research: sources/coccinelle/bundles/pcre2/pcre2-ocaml/examples/pcre2grep.ml

## Purpose
Implements a grep-like command-line tool on top of the PCRE2 OCaml binding.

## Important APIs/Data Structures
- Global flags controlling filenames, counts, inversion, numbering, silence, and whole-line mode.
- `parse_args` builds the compiled regexp and file list.
- `pcre2grep` processes one channel using `unsafe_pcre2_match` and an ovector from `make_ovector`.

## Control Flow
Command-line parsing sets grep behavior and compiles the pattern. Each file is read line by line, lines are matched with low-level PCRE2 entrypoints, and matches drive output/count/early-exit behavior according to the selected flags. Exit codes follow grep-like conventions.

## Dependencies
Depends on `Pcre2`, `Arg`, `Printf`, and standard file IO.

## Integration Points
Serves as a realistic example of using both high-level regexp compilation and lower-level matching APIs (`rflags`, `make_ovector`, `unsafe_pcre2_match`) for performance-sensitive streaming search.

## Risks
The whole-line mode is implemented partly through flags and partly by checking `ovector.(1)`, so semantics depend on low-level match details. The use of unsafe APIs shifts responsibility for correct buffer handling to the example code.

## Test/Build Signals
The tool's correctness is observable through grep-like behavior and exit status across stdin/single-file/multi-file runs. Errors such as unreadable files return code `2`.
