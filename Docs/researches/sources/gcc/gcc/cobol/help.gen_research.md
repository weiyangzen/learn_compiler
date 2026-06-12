# Research: sources/gcc/gcc/cobol/help.gen

## Purpose
`help.gen` is a tiny AWK generator that extracts command-line option help text and rewrites it into a C/C++-style `puts(...)` string list. It is a build-time text transformation artifact rather than a runtime COBOL front-end component.

## Important APIs/Data Structures
- AWK `BEGIN`/`END` blocks emit the wrapper `puts(` and closing `);`.
- The main range pattern `/^ {5}[-][[:alnum:]-]+/, /[.]  /` selects contiguous help text lines that begin with an indented option and stop at a line containing `.  `.
- `gsub` calls normalize each selected line by trimming description tails after `.  ` and removing leading indentation before quoting the line.

## Control Flow
- On startup, the script prints `puts(`.
- For each line inside the selected range, it rewrites the content into a C string literal line with an appended `\\n`.
- At EOF, it prints `);`, yielding a ready-to-embed output fragment.

## Dependencies
- Requires an AWK interpreter (`#! /usr/bin/awk -f`).
- Depends on its input following the expected help text formatting: five leading spaces before options and `.  ` as the terminator/normalization cue.

## Integration Points
- Intended for build-time generation of help text code, likely from manpage or option-description sources in the COBOL front end.
- Produces output suitable for inclusion in a C/C++ compilation unit that wants a single `puts(...)` call containing formatted usage text.

## Risks
- The parsing logic is format-sensitive. Small changes in the upstream help-text layout can silently produce incomplete or malformed output.
- The script performs simplistic substitutions and does not escape embedded quotes or backslashes beyond wrapping lines as literals, so unusual source text could break generated code.
- Because the selection is range-based, an unexpected `.  ` sequence could terminate extraction too early.

## Test/Build Signals
- Its small size and generated-output nature suggest build verification should compare emitted help text against a known sample rather than rely on unit tests.
- The shebang and pure-text transformation indicate it likely runs as part of a generation rule; failures would surface during build tooling, not compiler execution.
- Deterministic output makes it a good candidate for golden-file checks in any regeneration workflow.
