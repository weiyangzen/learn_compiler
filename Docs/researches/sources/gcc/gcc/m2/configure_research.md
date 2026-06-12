# Research: sources/gcc/gcc/m2/configure

## Purpose
This file is the generated Autoconf driver for the gm2 subdirectory. Its job is to probe the local build environment and materialize configuration results that the Modula-2 frontend can consume, especially the generated `gm2config.aci` header noted by the source comments.

## Important APIs/Data Structures
The important "interfaces" here are shell variables and generated artifacts rather than language-level APIs: `build/host/target`, `PACKAGE_*`, tool variables such as `CC`, `CPP`, `GREP`, `EGREP`, cached probe variables under `ac_cv_*`, `confdefs.h`, `config.status`, and the generated `gm2config.aci` plus `stamp-h`.

## Control Flow
The script parses command-line options and environment overrides, canonicalizes build/host/target triples, discovers a C compiler and preprocessor, checks selected libc and header capabilities, writes preprocessor defines into `confdefs.h`, and finally invokes `config.status` to generate configured outputs. It also emits a timestamp file when regenerating the header output.

## Dependencies
It depends on a POSIX shell environment, Autoconf support helpers such as `config.guess` and `config.sub`, a working C toolchain, and platform utilities like `grep`. Its probes explicitly test `stpcpy`, `sys/types.h`, directory headers, and `opendir`.

## Integration Points
This script is the executable form of `configure.ac`. Its outputs gate whether the gm2 frontend can be compiled with the expected portability defines and directory handling support. The generated `gm2config.aci` is the main handoff into the frontend build.

## Risks
Because this is generated code, manual edits are fragile and will be lost on regeneration. Host-specific failures can appear in compiler, preprocessor, or header sanity checks rather than in gm2 itself. Cross-build settings, cached `ac_cv_*` values, or user-supplied aliases can also hide configuration mistakes until later build stages.

## Test/Build Signals
Successful execution produces `gm2config.aci` and updates `stamp-h`. Failure points are explicit and early: invalid canonical triples, compiler/preprocessor sanity failures, missing acceptable `grep`/`egrep`, or failed header/library checks. Probe success also drives macros such as `HAVE_STPCPY`, `STDC_HEADERS`, `HAVE_SYS_TYPES_H`, and directory-related defines.
