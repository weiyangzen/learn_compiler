# Research: sources/coccinelle/bundles/parmap/Makefile

## Purpose
Acts as the Coccinelle bundle wrapper for the vendored `parmap` library, mapping the upstream source layout into the parent bundle build system.

## Important APIs/Data Structures
- Declares bundle metadata: `PACKAGE_DIR`, `MODULES`, `INTERFACES`, `C_OBJS`, `ARCHIVE`, `LIBRARY`, and `SRC_DIR`.
- Adds compile flags such as `_GNU_SOURCE` and `-I $(STDCOMPATDIR)`.
- `.prepare` runs upstream `./configure`.

## Control Flow
The Makefile mostly delegates to `../Makefile.bundles`. Before compilation, `.prepare` enters `parmap/src`, runs configuration, and touches a stamp file so generated compatibility sources exist.

## Dependencies
Depends on the bundle framework in `../Makefile.bundles`, upstream sources under `parmap/src`, and OCaml version variables such as `OCAMLATLEAST50`.

## Integration Points
This file is the point where the generic Coccinelle bundle machinery learns how to build Parmap's OCaml modules and C stubs inside the larger repository.

## Risks
If upstream `configure` stops generating the expected files, the bundle build breaks early. Version-specific include handling for OCaml 5 and Unix can also drift.

## Test/Build Signals
The clear signal is whether the bundle compiles after `.prepare`. `distclean` only extends the common clean target, so stale generated files can matter if the configure step changes.
