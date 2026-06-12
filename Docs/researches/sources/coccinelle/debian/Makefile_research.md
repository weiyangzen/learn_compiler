# Research: sources/coccinelle/debian/Makefile

## Purpose
Provides thin convenience targets for Debian source and binary package creation by delegating directly to `debuild`.

## Important APIs/Data Structures
The exposed make targets are `all` and `binary`, mapped to `debuild -S` and `debuild -uc -us`.

## Control Flow
There is no branching; `make all` emits a source package and `make binary` builds unsigned binary packages.

## Dependencies
Depends on Debian packaging tools, especially `debuild`, and on the surrounding `debian/` metadata being complete.

## Integration Points
Acts as a maintainer shortcut from inside the packaging subtree rather than a replacement for the main upstream build.

## Risks
Minimal wrapper logic means failures are usually opaque downstream tool errors rather than locally diagnosed issues.

## Test/Build Signals
The signal is whether `debuild` succeeds for the requested package type.
