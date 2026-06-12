# Research: sources/coccinelle/configure.ac

## Purpose
Defines the Autoconf configuration pipeline for Coccinelle, probing required tools, OCaml versions, optional features, bundled fallback packages, and substitution variables before any build starts.

## Important APIs/Data Structures
The operative interfaces are Autoconf and custom `AC_COCCI_*` macros such as `AC_INIT`, `AC_CONFIG_*`, `AC_PROG_OCAML`, `AC_CHECK_OCAMLVERSION`, `AC_REQ_COCCI_*`, `AC_COCCI_TOOL`, and many `AC_SUBST` variables including `COCCI_VERSION`, `PKG_CONFIG`, and `MENHIR`.

## Control Flow
The script executes top to bottom: initialize package metadata, verify base tools, normalize helper paths, validate OCaml compilers and support programs, check required packages, then branch through optional-feature setup and bundled-tool fallback logic.

## Dependencies
Depends on Autoconf, m4 macro sets under `setup/`, `version.sh`, `pkg-config`, the OCaml toolchain, and optional helpers such as `hevea`, `patchelf`, and `menhir`.

## Integration Points
This is the root handshake between the source tree and the host environment. Every normal build, packaging flow, and documentation rebuild depends on the substitutions and feature decisions emitted here.

## Risks
Environment-sensitive branching is the biggest risk. Regressions can hide in uncommon OCaml versions, missing-tool fallbacks, or bundled-package paths that are exercised less often than the default system-package path.

## Test/Build Signals
The decisive signal is whether `./configure` completes with coherent substitutions and expected warnings. Hard failures usually indicate incompatible OCaml or missing required tools; soft warnings point at optional docs or packaging capabilities.
