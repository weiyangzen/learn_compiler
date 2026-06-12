# Research: sources/gcc/gcc/config/alpha/netbsd.h

## Purpose
This header adapts the Alpha target to NetBSD/ELF conventions. It strips Alpha’s language builtins, forwards to NetBSD-wide CPP and link spec fragments, and adjusts profiling and endfile behavior for the OS.

## Important APIs/Data Structures
- `TARGET_OS_CPP_BUILTINS()` delegates to `NETBSD_OS_CPP_BUILTINS_ELF()`.
- `SUBTARGET_LANGUAGE_CPP_BUILTINS()` is explicitly disabled because NetBSD does not use the Alpha `LANGUAGE_*` builtins.
- `EXTRA_SPECS` publishes NetBSD link, entry-point, and endfile fragments.
- `LINK_SPEC`, `CPP_SPEC`, and `ENDFILE_SPEC` override the base target defaults.

## Control Flow
- During preprocessing, NetBSD-wide ELF macros are injected and Alpha language-specific macros are suppressed.
- Linker spec expansion routes through `%(netbsd_link_spec)` and forces the Alpha-side `-G`, `-relax`, and optimization defaults.
- Endfile selection adds `crtfm` when fast-math options are present, then appends the NetBSD-provided endfile fragment.

## Dependencies
- Depends on NetBSD support macros defined elsewhere in GCC, especially `NETBSD_CPP_SPEC`, `NETBSD_LINK_SPEC_ELF`, and `NETBSD_ENDFILE_SPEC`.
- Builds on top of the common Alpha target and likely Alpha ELF behavior.

## Integration Points
- Integrates the Alpha backend with shared NetBSD GCC infrastructure instead of re-specifying all OS policy locally.
- `NETBSD_ENTRY_POINT` is exported as `__start` for downstream spec composition.

## Risks
- Suppressing `SUBTARGET_LANGUAGE_CPP_BUILTINS` changes source-level compatibility relative to other Alpha targets and must remain intentional.
- Because most behavior is delegated to shared NetBSD macros, drift in those shared definitions can change Alpha behavior indirectly.
- Fast-math endfile handling is easy to miss in narrow test matrices.

## Test/Build Signals
- Validation comes from NetBSD Alpha preprocessing and linking tests, especially entry-point selection and `-ffast-math` endfile insertion.
- `HAVE_ENABLE_EXECUTE_STACK` is a build/configuration signal that executable-stack support is expected in this target family.
