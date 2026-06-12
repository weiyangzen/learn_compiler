# Research: sources/bison/build-aux/cross-options.pl

## Purpose
Perl formatter that converts option listings plus scanner directives into a Texinfo cross-reference table between command-line options and `%` directives.

## Important APIs/Data Structures
The file is intentionally small and declarative; its key “API” is the generated input it provides to surrounding Autotools or CI machinery.

## Control Flow
The file is largely declarative and is consumed directly by the surrounding build/test tooling rather than by a deep internal control flow.

## Dependencies
Consumes scanner source and option listings via Perl plus external `grep`, then emits Texinfo table rows on stdout.

## Integration Points
Bison bootstrap/build infrastructure.

## Risks
Risks are mostly operational: stale generated files, broken release packaging, drift in external tool assumptions, or scripts that silently stop updating the intended artifacts.

## Test/Build Signals
Content signal: validates generated files or diagnostics with targeted grep checks.
