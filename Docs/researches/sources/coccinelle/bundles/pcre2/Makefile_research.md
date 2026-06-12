# Research: sources/coccinelle/bundles/pcre2/Makefile

## Purpose
Bundle wrapper Makefile for the vendored `pcre2-ocaml` library inside the Coccinelle tree.

## Important APIs/Data Structures
- Declares module/archive metadata for `pcre2`.
- Sets `C_LIBS=pcre2-8` and threads `PCRE_CFLAGS`/`PCRE_LIBS` into compile and link flags.
- Uses `SRC_DIR=pcre2-ocaml/lib`.

## Control Flow
The file delegates almost everything to `../Makefile.bundles`, contributing only the library-specific module set, C library dependency, and extra flags.

## Dependencies
Depends on the bundle build framework, `libpcre2-8`, and optional pkg-config-derived flag variables.

## Integration Points
This is the layer that makes the upstream PCRE2 OCaml binding consumable as part of the larger Coccinelle bundle system.

## Risks
Mismatch between configured `PCRE_*` flags and the installed C library can cause build or runtime linker failures. The wrapper itself is thin, so it trusts external variables heavily.

## Test/Build Signals
Bundle compilation and linkage against `pcre2-8` are the main signals. `distclean` is intentionally empty beyond declaration, so cleanup expectations are minimal.
