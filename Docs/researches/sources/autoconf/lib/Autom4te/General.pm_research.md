# Research: sources/autoconf/lib/Autom4te/General.pm

## Purpose
`Autom4te::General` provides shared process-level behavior for Autoconf Perl front ends: common CLI flags, debug/verbose toggles, temporary-directory management, shell quoting, duplicate removal, and normalized exit handling.

## Important APIs/Data Structures
Exported globals are `$debug`, `$force`, `$help`, `$me`, `$tmp`, `$verbose`, and `$version`. Primary functions are `debug`, `getopt`, `shell_quote`, `mktmpdir`, and `uniq`, with a local `END` block that normalizes process exit semantics and checks for `STDOUT` close failures.

## Control Flow
Module load initializes exported process globals. `getopt` prepends standard options to a user-supplied option hash, delegates parsing to `Autom4te::Getopt::parse_options`, and then enables or silences `note` and `verb` channels based on verbosity. `mktmpdir` allocates an absolute temporary directory and stores it in `$tmp`, retaining it when debug mode is on. `END` runs on interpreter shutdown, maps Perl's sometimes-odd exit codes to a saner nonzero status, closes `STDOUT`, and forces exit code `1` if output flushing failed.

## Dependencies
It uses `Carp`, `Exporter`, `File::Basename`, `File::Spec`, `File::stat`, `File::Temp`, `IO::File`, and local modules `Autom4te::ChannelDefs`, `Autom4te::Channels`, and `Autom4te::Getopt`.

## Integration Points
Any Autoconf Perl executable can import this module to get uniform `--help`, `--version`, `--verbose`, `--debug`, and `--force` behavior plus shared tempdir handling. Its channel setup ties CLI state directly into the diagnostics layer provided by `Autom4te::Channels`.

## Risks
The `END` block affects global process behavior, so embedding or reusing this module in atypical Perl contexts can change expected shutdown semantics. `shell_quote` is conservative for filenames but not a general-purpose command-construction API. There is also overlap with `Autom4te::FileUtils::handle_exec_errors`, which can create subtle differences depending on which helper a caller uses.

## Test/Build Signals
Observable signals are standard-option behavior, verbose/debug-controlled diagnostics, tempdir cleanup behavior when debugging is off, and failure propagation when closing standard output fails after emitting `--help` or `--version` text.
