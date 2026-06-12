# Research: sources/coccinelle/bundles/parmap/parmap/Makefile

## Purpose
Provides the upstream Dune-based build, install, test, clean, and doc entrypoints for the standalone Parmap package.

## Important APIs/Data Structures
- Variables normalize `PREFIX`, `LIBDIR`, and `DESTDIR` into `INSTALL_ARGS`.
- Targets: `default`, `install`, `test`, `clean`, and `doc`.
- `DUNE` and `DUNE_ARGS` centralize the actual build tool invocation.

## Control Flow
Every target delegates directly to `dune`: build `@install`, install artifacts, run `runtest`, clean the workspace, or build `@doc`.

## Dependencies
Requires Dune and the package's dune files. It also depends on shell environment overrides for install destinations.

## Integration Points
Useful when building or validating the vendored Parmap copy outside the higher-level Coccinelle bundle wrapper.

## Risks
Because it is thin, most risk is in mismatched dune metadata rather than this Makefile. Incorrect install-path overrides can place artifacts unexpectedly.

## Test/Build Signals
`make test` maps directly to `dune runtest`, so it is the canonical packaged test signal. `make doc` is the documentation-generation signal.
