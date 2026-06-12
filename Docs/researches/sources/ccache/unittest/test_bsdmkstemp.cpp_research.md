# Research: sources/ccache/unittest/test_bsdmkstemp.cpp

## Purpose
This Windows-only unit test validates the `bsd_mkstemps` compatibility implementation and its Windows-specific collision and permission behavior.

## Important APIs/Data Structures
- The test includes `<win32/mktemp.h>` and uses `bsd_mkstemps` plus `bsd_mkstemp_set_random_source`.
- `ScopedHANDLE` is a local RAII wrapper around raw `HANDLE` values used to manage Windows file handles safely inside tests.
- `TestUtil::TestContext` provides the test workspace, and `util::Fd` wraps returned CRT file descriptors.
- Subcases cover successful creation, suffix preservation, existing file retry, pending-delete retry, existing directory retry, and ACL-based permission denial.

## Control Flow
The test seeds deterministic name generation by installing a custom random source that increments a `uint16_t` value each call, so successive names become predictable (`AAAAAA`, then `BBBBBB`, and so on). Each subcase sets up a specific filesystem state, calls `bsd_mkstemps`, and asserts either the resulting filename, successful descriptor creation, or `errno == EACCES`. The ACL subcase first sanity-checks whether the underlying environment honors Windows ACLs and emits a message instead of failing if it does not.

## Dependencies
This file depends on doctest, local test utilities, ccache fd/wincompat helpers, the Windows API (`sddl.h`, `CreateFileA`, `CreateDirectoryA`, ACL types), and the compatibility header from `win32-compat`.

## Integration Points
It is conditionally added by `unittest/CMakeLists.txt` only on `WIN32`, directly exercising the vendored `mktemp.c` shim in a way the rest of the codebase can trust.

## Risks
The test is platform-specific and sensitive to real Windows filesystem semantics; environments like Wine or unusual permissions models can weaken its signal, which is why one subcase explicitly tolerates broken ACL emulation. The deterministic random hook must also be reset correctly to avoid cross-test contamination.

## Test/Build Signals
This is the clearest direct signal for the `mktemp.c` shim. Passing results confirm collision retries, suffix handling, errno normalization for pending-delete and directory cases, and basic permission-denied behavior on Windows.
