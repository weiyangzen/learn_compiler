# Research: sources/coccinelle/bundles/parmap/configure.ac

## Purpose
Autoconf script for the bundled Parmap copy, responsible for probing platform features and generating compatibility sources/headers used by the build.

## Important APIs/Data Structures
- `AC_CHECK_FUNCS([sched_setaffinity thread_policy_set])` probes Linux and macOS affinity APIs.
- Detects OCaml tools and extracts `OCAMLVERSION`.
- `AC_CONFIG_FILES` generates `parmap_compat.ml`, `bytearray.ml`, and `parmap.ml`.
- `AC_CONFIG_HEADERS` generates `setcore_stubs.h`.

## Control Flow
The script checks tools and version numbers, then sets comment markers (`BEGIN_FROM_*`, `END_FROM_*`) that template files use to include or exclude version-specific code. Finally it emits configured source files and headers with `AC_OUTPUT`.

## Dependencies
Depends on autoconf, the OCaml compiler, and `.in` template files in `parmap/src`.

## Integration Points
This is upstream Parmap's configuration entrypoint. The bundle wrapper calls it before compiling OCaml and C sources so the generated compatibility layer matches the local compiler and OS.

## Risks
String-based OCaml version comparisons are brittle if unanticipated version formats appear. Mis-detected affinity features would create broken declarations in `setcore_stubs.h`.

## Test/Build Signals
Successful `./configure` generation of the configured `.ml` files and header is the main signal. Later C compilation of `setcore_stubs.c` and OCaml compilation of compatibility files indirectly validate the probe results.
