# Research: sources/gcc/gcc/config/vxworks.h

## Purpose
This is the central GCC target configuration header for normal VxWorks ports. It defines driver initialization, preprocessor policy, header search behavior, linker/startfile/library specs, TLS and constructor policies, builtin OS macros, DWARF defaults, and several target capability overrides.

## Important APIs/data structures
- Driver integration: `GCC_DRIVER_HOST_INITIALIZATION` binds `vxworks_driver_init`.
- Header and preprocessor specs: `SYSROOT_HEADERS_SUFFIX_SPEC`, `VXWORKS_ADDITIONAL_CPP_SPEC`, `VXWORKS_OS_CPP_BUILTINS`.
- Link specs: `VXWORKS_LIB_SPEC`, `VXWORKS_LINK_SPEC`, `VXWORKS_LIBGCC_SPEC`, `VXWORKS_STARTFILE_SPEC`, `VXWORKS_ENDFILE_SPEC`, `STARTFILE_PREFIX_SPEC`.
- Capability macros: `VXWORKS_HAVE_TLS`, `TARGET_VXWORKS_VAROFF`, `TARGET_VXWORKS_GOTTPIC`, `TARGET_VXWORKS_HAVE_CTORS_DTORS`, `TARGET_LIBC_HAS_FUNCTION`.
- Hook exports: `VXWORKS_OVERRIDE_OPTIONS`, `TARGET_ASM_CONSTRUCTOR`, `TARGET_ASM_DESTRUCTOR`, `TARGET_EMIT_CALL_BUILTIN___CLEAR_CACHE`.

## Control flow
The header branches heavily on `TARGET_VXWORKS7` and `TARGET_VXWORKS_RTP`. For VxWorks 7 it prefers sysroot-relative headers, native TLS, `/usr/lib/common` library layouts, and different builtins such as `_VSB_CONFIG_FILE`. For pre-7 systems it assumes stricter separation between kernel and RTP headers, uses fixincludes-oriented suffixes, and disables native TLS. Linker specs further branch on shared versus non-static links, RTP versus kernel mode, and shared-libgcc availability.

## Dependencies
It depends on GCC’s spec language, generic GNU user support, option variables like `flag_isoc99`, and lower-level VxWorks helpers implemented in `vxworks.cc` and `vxworks-driver.cc`. Many macros are expected to be consumed by architecture-specific VxWorks ports layered on top of this header.

## Integration points
This header is the contract between generic GCC machinery and architecture-specific VxWorks backends. It feeds the driver, preprocessor, linker invocation, libgcc selection, TLS setup, constructor emission, debug info defaults, and C library capability checks. Several wrapper headers under `config/vxworks/` also rely on the OS macro policy defined here.

## Risks
The spec strings are dense and cross-couple environment variables, sysroot layout, multilib mode, and shared/static rules. Small mistakes can silently break header resolution or link closures. The VxWorks 6 versus 7 split is particularly fragile because runtime, header, and toolchain expectations differ substantially. The header also encodes policy about Dinkumware/C++ compatibility and libgcc ordering that could regress if external libraries change.

## Test/build signals
Strong signals are target-specific driver tests that dump specs or final commands for kernel, RTP, static, shared, and VxWorks 6/7 cases. Execution tests around TLS, constructor ordering, and DWARF generation matter as well. Build success across multiple architecture ports is a practical signal because many macros are consumed indirectly.
