# Research: sources/automake/lib/Automake/General.pm

## Purpose
Holds small, process-wide utilities shared by Automake Perl code: de-duplication, predicate negation over lists, and a reliable program-name variable.

## Important APIs/Data Structures
Exports `uniq`, `none`, and `$me`. `$me` is initialized from `basename($0)` and is reused in diagnostics. The `END` block forces a checked close of `STDOUT`.

## Control Flow
`uniq` preserves first-seen order while removing duplicates through a `%seen` hash. `none` iterates until a predicate succeeds, then returns false; otherwise it returns true. At interpreter shutdown, `END` closes `STDOUT` and converts a close failure into a nonzero process status.

## Dependencies
Uses `Exporter` and `File::Basename`; otherwise it is intentionally minimal.

## Integration Points
`Automake::Variable` imports `uniq` to preserve variable output order while collapsing duplicates. The checked-`STDOUT` shutdown path affects any Automake command that writes generated output or help/version text.

## Risks
The `END` block changes exit status late in process teardown, so callers must tolerate I/O failures surfacing after normal work appears complete. `uniq` stringifies keys, which is correct for Automake’s current scalar use but would collapse different references sharing the same string form.

## Test/Build Signals
The explicit `STDOUT` close guard is a build/runtime reliability signal: truncated pipes and write errors should fail the process. Distribution is declared by `sources/automake/lib/Automake/local.mk`.
