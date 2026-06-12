# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_platform_acl.h

## Purpose
Computes internal ACL capability macros from lower-level platform feature macros.

## Important APIs/data structures
- Defines `ARCHIVE_ACL_POSIX1E` when FreeBSD, SunOS, or libacl-style POSIX.1e ACL support is available.
- Defines `ARCHIVE_ACL_NFS4` when FreeBSD NFSv4, SunOS NFSv4, Darwin, or librichacl support is available.
- Defines `ARCHIVE_ACL_SUPPORT` if either family is present.
- Enforces internal-only inclusion except for test builds.

## Control flow
This header is entirely compile-time logic. It reads preexisting `ARCHIVE_ACL_*` feature macros and synthesizes higher-level yes/no capability markers for the rest of libarchive.

## Dependencies
- Assumes prior platform configuration has defined the lower-level ACL feature macros.
- Depends on `__LIBARCHIVE_BUILD` or `__LIBARCHIVE_TEST_COMMON` guards.

## Integration points
Code that conditionally compiles ACL read/write support can use these aggregate macros instead of reasoning about every operating-system-specific probe directly.

## Risks
The header is only as accurate as the lower-level feature probes it consumes. If configuration scripts rename or mis-set those probes, ACL code may be silently enabled or disabled incorrectly.

## Test/build signals
Builds across ACL-capable and ACL-incapable platforms are the main signal. Preprocessor-level tests or compilation of ACL-dependent modules should confirm the synthesized macros match expectations.

