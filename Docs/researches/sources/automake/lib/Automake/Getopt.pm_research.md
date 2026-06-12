# Research: sources/automake/lib/Automake/Getopt.pm

## Purpose
Wraps `Getopt::Long` so Automake command-line parsing follows GNU-style diagnostics instead of raw Perl option-parser output.

## Important APIs/Data Structures
Exports `getopt` but implements the parser as `parse_options`. It configures `Getopt::Long` with `bundling` and `pass_through`, then post-processes `@ARGV` to distinguish “missing required argument” from “unrecognized option”.

## Control Flow
The wrapper first delegates to `GetOptions`, which only fails for specification bugs because unrecognized options are passed through. If option-like tokens remain in `@ARGV`, it reconstructs a set of options that require string arguments, strips `--` when present, and emits a `fatal` diagnostic with GNU-style “Try '$0 --help'” text.

## Dependencies
Uses `Getopt::Long`, `Carp` (`confess`, `croak`), `Exporter`, and `Automake::ChannelDefs` for `fatal`.

## Integration Points
Intended for Automake front-end scripts that need consistent CLI behavior; the module is shipped in `sources/automake/lib/Automake/local.mk`. Its behavior complements `Automake::General`’s checked output path for `--help`/`--version` style commands.

## Risks
There is a naming mismatch between exported `getopt` and implemented `parse_options`, which means consumers must know the intended symbol arrangement or another wrapper must exist elsewhere. Post-processing only special-cases options declared as `=s`, so non-string required arguments are not differentiated here.

## Test/Build Signals
The file’s POD states GNU Coding Standards conformance, and the leftover-`@ARGV` checks encode the expected user-facing error text. Packaging through `dist_perllib_DATA` marks it as a runtime support module rather than generated code.
