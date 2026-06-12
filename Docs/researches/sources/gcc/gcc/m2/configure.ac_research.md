# Research: sources/gcc/gcc/m2/configure.ac

## Purpose
This file is the compact Autoconf source for the gm2 configuration step. It declares which platform facts the gm2 sub-build needs and which configured output file should be produced.

## Important APIs/Data Structures
Its main units are Autoconf macros: `AC_INIT`, `AC_CANONICAL_BUILD`, `AC_CANONICAL_HOST`, `AC_CANONICAL_TARGET`, `AC_CHECK_FUNCS`, `AC_CHECK_HEADERS`, `AC_HEADER_DIRENT`, `AC_CHECK_LIB`, `AC_CONFIG_HEADERS`, and `AC_OUTPUT`. The one configured artifact is `gm2config.aci`, with `stamp-h` used as a side effect marker.

## Control Flow
At configure-generation time, these macros expand into the large `configure` script. At configure-run time, the intended sequence is: establish package identity, canonicalize system triples, probe for `stpcpy`, verify directory and type headers, optionally define `HAVE_OPENDIR` after a libc check, then generate `gm2config.aci`.

## Dependencies
The file depends on Autoconf semantics rather than direct runtime libraries. The declared probes target the host C environment, especially header visibility and the presence of `opendir`.

## Integration Points
Its most visible integration point is the comment that `gm2spec.cc` needs access to configuration values. In practice this file is the authoritative source for what the generated `configure` script will test and what the gm2 build will consider configurable.

## Risks
The file is intentionally small, so each macro matters. Missing probes here will not be recovered elsewhere. There is also a maintenance risk that `configure.ac` and the committed generated `configure` diverge if regeneration is skipped after edits.

## Test/Build Signals
A healthy build flow is: regenerate `configure` from this source, run it successfully, and observe creation of `gm2config.aci`. Probe coverage is intentionally narrow, so build failures related to undeclared platform assumptions are a signal that this file may need additional checks rather than downstream patching.
