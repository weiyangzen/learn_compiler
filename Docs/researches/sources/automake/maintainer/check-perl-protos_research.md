# Research: sources/automake/maintainer/check-perl-protos

## Purpose
`check-perl-protos` verifies that Perl subroutines defined in input text have matching forward declarations with identical prototypes. It is a static maintainer check aimed at Perl source hygiene.

## Important APIs/Data Structures
- It slurps stdin into `@lines`, then constructs `%forwards` from lines matching `sub name(proto);` and `%subs` from lines matching `sub name(proto)`.
- `$error_count` accumulates missing-prototype and mismatch findings.
- Prototype strings are compared verbatim, not normalized semantically.

## Control Flow
- The script parses all input lines once to build the forward-declaration and implementation maps.
- It then iterates through every implemented subroutine in `%subs`.
- For each subroutine it either reports a missing forward declaration or a prototype mismatch via `warn`.
- Exit status is `0` on no findings and `1` otherwise.

## Dependencies
- Requires Perl with `strict` and `warnings`.
- Consumes source text from stdin rather than reading named files directly.
- Uses only simple regexes; there are no external tool dependencies.

## Integration Points
- Intended for maintainer checks over Automake's Perl sources.
- It can be embedded easily in make or CI rules by piping Perl source files into it.
- Because it ignores source locations, it is best suited as a coarse gate rather than a user-facing linter.

## Risks
- The regex parser is intentionally simple and may miss multiline or noncanonical declaration styles.
- It reports only by subroutine name, not file/line, which can slow debugging for large inputs.
- Verbatim prototype comparison means stylistic differences may be treated as mismatches even if semantically tolerated.

## Test/Build Signals
- A nonzero exit status is the main maintainer-check signal.
- Warning text distinguishes missing declarations from mismatched prototypes.
- Because the script operates on stdin, testing is straightforward with small crafted Perl snippets covering the two failure classes.
