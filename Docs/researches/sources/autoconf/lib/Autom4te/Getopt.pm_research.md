# Research: sources/autoconf/lib/Autom4te/Getopt.pm

## Purpose
`Autom4te::Getopt` wraps `Getopt::Long` to give Autoconf-family tools GNU-style command-line error behavior, especially for unknown options and missing option arguments.

## Important APIs/Data Structures
The operative API is `parse_options(%option)`. It configures `Getopt::Long` with `"bundling"` and `"pass_through"`, inspects `%option` to infer which switches require string arguments, and reports failures through `fatal`. There is no persistent object state.

## Control Flow
`parse_options` delegates initial parsing to `Getopt::Long::GetOptions`. Because unrecognized options are passed through, the post-parse branch inspects `@ARGV`: `--` is consumed, a leftover option that matches a known argument-taking switch triggers a "requires an argument" fatal error, and any other leftover switch triggers an "unrecognized option" fatal error.

## Dependencies
It uses `Carp`, `Exporter`, `Getopt::Long`, and `Autom4te::ChannelDefs::fatal`. The implementation relies on option-spec strings ending in `=s` to detect required option arguments.

## Integration Points
`Autom4te::General::getopt` is the main in-tree consumer and layers common `--help`, `--version`, `--verbose`, `--debug`, and `--force` handling on top of this parser. The module is part of the shared CLI behavior expected by autom4te-style front ends.

## Risks
The wrapper only reasons about argument-taking options expressed as string-valued `=s` specs, so more complex `Getopt::Long` forms are less explicitly modeled in the custom error path. The exported symbol list names `getopt`, while the implementation uses `parse_options`, so callers effectively rely on fully qualified access rather than the advertised export.

## Test/Build Signals
Correct behavior is visible in command-line diagnostics: GNU-style "Try '$0 --help' for more information" messages, correct handling of `--`, and pass-through parsing that leaves non-option arguments untouched until tool-specific logic consumes them.
