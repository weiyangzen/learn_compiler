# Research: sources/coccinelle/bundles/stdcompat/Makefile

## Purpose
This top-level `Makefile` is a thin wrapper around `stdcompat-current`. It builds the vendored `stdcompat` package in its subdirectory and copies the resulting artifacts into the parent bundle directory for Coccinelle consumption.

## Important APIs/Data Structures
- Targets: `all`, `clean`, `distclean`.
- `all` target:
  `cd stdcompat-current; $(MAKE) && cp *.mli *.cmi *.cmx *.cma *.cmxa *.a *.so ..`
- `clean` removes parent-directory OCaml artifacts, then removes compiled outputs inside `stdcompat-current`.

## Control Flow
- `make all` descends into `stdcompat-current`, runs its own build system, and copies interface/library artifacts upward.
- `make clean` removes copied artifacts in the wrapper directory and then cleans selected compiled files inside `stdcompat-current`.
- `distclean` delegates entirely to `clean`.

## Dependencies
- Relies on `stdcompat-current/Makefile` or equivalent default build target existing and succeeding.
- Assumes Unix shell semantics and filename extensions like `.so`, `.a`, `.cmx`, `.cmxa`.

## Integration Points
- Acts as the bridge between the vendored package subtree and the surrounding Coccinelle bundle layout.
- The copy step makes the parent directory look like a flattened package artifact cache.

## Risks
- The copy patterns are platform-specific and align with the bundle README’s warning about filename conventions.
- The wrapper does not copy `.cmxs` or Windows dynamic library variants, so non-Unix packaging may be incomplete here.
- It assumes the sub-build emits artifacts directly in `stdcompat-current` rather than deeper build directories.

## Test/Build Signals
- The build signal is whether `$(MAKE)` succeeds inside `stdcompat-current` and produces the expected OCaml library files.
- Clean target coverage is partial and tailored to the bundle’s expected artifact set.
