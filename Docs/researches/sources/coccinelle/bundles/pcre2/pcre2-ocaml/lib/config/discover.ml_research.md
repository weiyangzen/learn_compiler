# Research: sources/coccinelle/bundles/pcre2/pcre2-ocaml/lib/config/discover.ml

## Purpose
Uses Dune Configurator to discover compiler and linker flags for `libpcre2-8`.

## Important APIs/Data Structures
- Builds a default package configuration with `-lpcre2-8`.
- Optionally queries pkg-config package `libpcre2-8`.
- Writes `c_flags.sexp` and `c_library_flags.sexp`.

## Control Flow
Inside `C.main`, the script first tries to acquire pkg-config support. If unavailable or the query fails, it falls back to the default hardcoded linker flag, then emits the chosen flags as S-expressions for Dune consumption.

## Dependencies
Depends on `Configurator.V1` and optional `pkg-config` metadata.

## Integration Points
This is the bridge between the OCaml/Dune build and the system-installed PCRE2 C library.

## Risks
Fallback behavior may compile with insufficient include flags on nonstandard installations. Successful pkg-config discovery is therefore important for portability.

## Test/Build Signals
The main signal is whether downstream Dune compilation of the C stubs succeeds using the emitted flags.
