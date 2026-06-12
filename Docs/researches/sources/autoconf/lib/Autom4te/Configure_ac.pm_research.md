# Research: sources/autoconf/lib/Autom4te/Configure_ac.pm

## Purpose
`Autom4te::Configure_ac` locates a package's Autoconf input file, preferring `configure.ac` while still supporting the obsolete `configure.in` name.

## Important APIs/Data Structures
It exports two functions: `find_configure_ac` and `require_configure_ac`. There is no object state; the key data is the pair of canonicalized candidate paths for `configure.ac` and `configure.in`.

## Control Flow
`find_configure_ac` normalizes the two candidate file names under an optional directory argument. If `configure.in` exists, it emits an `obsolete` diagnostic; if both files exist, it emits an `unsupported` diagnostic and returns `configure.ac`, otherwise it returns `configure.in`. If neither legacy case applies, it returns the `configure.ac` path whether or not the file exists. `require_configure_ac` wraps this and raises a fatal error if the selected path is absent.

## Dependencies
It depends on `Autom4te::ChannelDefs` and `Autom4te::Channels` for diagnostics. The implementation also calls `File::Spec->canonpath` and `File::Spec->catfile`, so it relies on the `File::Spec` package being available at runtime.

## Integration Points
This is the boundary between generic tool startup and project-local Autoconf input discovery. Any autom4te-style command that needs a package root can use this module to standardize `configure.ac` versus `configure.in` behavior and warnings.

## Risks
The main semantic risk is ambiguous projects that still carry both files; the module resolves that ambiguity by warning and proceeding with `configure.ac`. There is also an implementation dependency on `File::Spec` APIs that is not explicitly loaded in this file, making successful execution partly dependent on broader process state.

## Test/Build Signals
Expected signals are the `obsolete` warning when only `configure.in` is present, the `unsupported` warning when both files exist, and a fatal failure from `require_configure_ac` when no usable Autoconf input file is found.
