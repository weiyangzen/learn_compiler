# Research: sources/autoconf/lib/Autom4te/Config.pm

## Purpose
`Autom4te::Config` is a stub configuration module that exports the minimal configuration values needed by `Autom4te::ChannelDefs` and related fetch/build machinery.

## Important APIs/Data Structures
The module exports two package globals: `$PACKAGE_BUGREPORT` and `$perl_threads`. There are no functions and no internal state beyond these constants.

## Control Flow
Load-time behavior is trivial: the module declares strict/warnings, sets the exported variables, and returns true. There is no runtime logic beyond Perl module initialization.

## Dependencies
It depends only on core Perl `Exporter`. The comments tie it to `build-aux/fetch.pl` and to `configure.ac`, where the bug-report address is duplicated.

## Integration Points
`Autom4te::ChannelDefs` consumes `$PACKAGE_BUGREPORT` to format internal-error output and checks `$perl_threads` to decide whether to load thread support. The file exists specifically because Autoconf cannot reuse Automake's generated `Config.pm` directly.

## Risks
The main risk is manual drift: the comment explicitly says the bug-report address must stay synchronized with `configure.ac`. Because this is a stub rather than generated output, future additions to downstream consumers can silently outgrow the exported surface.

## Test/Build Signals
There are no active probes. Build correctness is signaled indirectly by successful loading of `Autom4te::ChannelDefs` and by diagnostics using the expected bug-report address while thread support remains disabled.
