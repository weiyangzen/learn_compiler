# Research: sources/gcc/config/glibc21.m4

## Purpose
`glibc21.m4` detects whether the host headers identify GNU libc 2.1 or newer and exports that result for conditional build logic.

## Important APIs/Data Structures
The file defines `jm_GLIBC21`, caches its answer in `ac_cv_gnu_library_2_1`, and publishes `GLIBC21` with `AC_SUBST`. Detection is a preprocessor-only scan over `<features.h>`.

## Control Flow
Configure runs `AC_EGREP_CPP` against a tiny program that checks `__GNU_LIBRARY__`, `__GLIBC__`, and `__GLIBC_MINOR__`. A successful match sets the cache variable to `yes`; otherwise `no`, after which `GLIBC21` is assigned from the cache.

## Dependencies
The macro depends on glibc exposing the expected version macros in `<features.h>`. It does not need linking or execution, so it remains safe in cross builds.

## Integration Points
Consumers can branch on substituted `GLIBC21` in makefiles or shell fragments when enabling behavior that assumes glibc 2.1-era APIs or semantics.

## Risks
Header-based detection can diverge from the runtime libc in mixed sysroot or SDK setups. Non-glibc libcs that provide compatibility headers will still resolve to `no`, so downstream logic must treat the result as glibc-specific, not generic capability detection.

## Test/Build Signals
The main signal is `checking whether we are using the GNU C Library 2.1 or newer... yes|no`. Builds consuming `GLIBC21` should behave deterministically across reruns because the result is cached.
