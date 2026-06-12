# Research: sources/gcc/contrib/dg-out-generator.pl

## Purpose
`dg-out-generator.pl` turns program output read from `STDIN` into ready-to-paste DejaGNU `dg-output` directives. It automatically escapes Tcl/ARE metacharacters and optionally masks user-specified substrings like paths or filenames with `.*`.

## Important APIs/Data Structures
The main helper is `gboundary($str)`, which generates a random marker absent from the current input line so replacement placeholders can survive the escaping pass. The CLI argument list becomes a regex alternation stored in `$escapees`, and each output line is wrapped as a `// { dg-output {...} }` comment.

## Control Flow
For each input line, the script optionally substitutes sensitive substrings with a unique boundary token, escapes characters special to Tcl ARE syntax, normalizes the trailing newline to a tolerant `(\n|\r\n|\r)` expression, converts the temporary boundary back to `.*`, and prints the final directive line. The boundary step is skipped when no masking arguments are given to avoid degenerate replacements.

## Dependencies
It uses core Perl features plus `strict`, `warnings`, and `POSIX 'floor'`. No external GCC-specific module is required.

## Integration Points
The script is intended for testsuite authors capturing actual program output and converting it into DejaGNU expectations. The usage comment demonstrates piping a program's combined stdout/stderr through this tool while masking the source filename.

## Risks
Boundary generation uses `rand` without seeding concerns being relevant, but its randomness means output is not fully deterministic internally even though final emitted directives are. Escaping logic is line-oriented and assumes each expected diagnostic can be represented independently; multiline semantic grouping is left to the user.

## Test/Build Signals
No automated tests are included. The embedded usage example and the exact generated `dg-output` comment syntax are the primary behavioral signals for maintainers.
