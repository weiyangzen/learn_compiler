# Research: sources/gcc/gcc/config/netbsd-protos.h

## Purpose
This header is a narrow declaration point for NetBSD target helper functions shared across NetBSD configuration files.

## Important APIs/data structures
- Declares `extern void netbsd_patch_builtins (void);`.

## Control flow
None locally. The file only makes `netbsd_patch_builtins` visible to other NetBSD target files, especially macro-expanded initialization hooks.

## Dependencies
- Depends on a matching definition in `netbsd.cc`.

## Integration points
- Included by `netbsd.cc` itself and by `netbsd.h`, where `SUBTARGET_INIT_BUILTINS` calls `netbsd_patch_builtins()`.

## Risks
- Minimal file, but declaration/definition drift would break the target build.
- Because the symbol is injected through macros, missing prototypes can surface as build warnings or errors late in configuration integration.

## Test/build signals
- Build signal is successful compilation of NetBSD target sources including `netbsd.h`.
- No direct runtime tests; coverage comes indirectly from builtin initialization tests and compile/link of NetBSD targets.

