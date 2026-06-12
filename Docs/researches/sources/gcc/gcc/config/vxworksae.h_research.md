# Research: sources/gcc/gcc/config/vxworksae.h

## Purpose
This header adapts the normal VxWorks GCC configuration to the restricted VxWorks AE/653/MILS environment. It strips out RTP-oriented behavior, changes header search policy, simplifies linker/library specs, and fixes capability assumptions such as lack of native TLS and ctor/dtor section support.

## Important APIs/data structures
- Header search macro `VXWORKSAE_TARGET_DIR(SUBDIR)` using `WIND_BASE`.
- Replacement `VXWORKS_ADDITIONAL_CPP_SPEC` with `mvthreads` and `AE653_BUILD` handling.
- Simplified specs: `VXWORKS_LIB_SPEC`, `VXWORKS_LINK_SPEC`, `VXWORKS_LIBGCC_SPEC`, `VXWORKS_STARTFILE_SPEC`.
- Capability overrides: `TARGET_VXWORKS_HAVE_CTORS_DTORS 0`, `VXWORKS_HAVE_TLS 0`, `VXWORKS_KIND_AE`, `VX_CPU_PREFIX ""`.
- Builtins hook `VXWORKS_OS_CPP_BUILTINS()`.

## Control flow
The header branches mainly on the `mvthreads` command-line mode when constructing additional include paths and predefined macros. Otherwise it globally disables RTP-specific and advanced runtime features, reducing the environment to relocatable kernel-style linking and minimal OS builtins.

## Dependencies
It is intended to layer on top of the common VxWorks configuration and assumes those base macros exist to be overridden. It also depends on the Wind River directory layout under `WIND_BASE/target`.

## Integration points
Architecture-specific AE ports include this after their common VxWorks layer. The overridden specs alter preprocessing, linking, debug defaults, and TLS behavior for every compile and link targeting AE.

## Risks
Because the file intentionally removes features, the main risk is inherited assumptions from shared VxWorks code that still expect RTP, constructors, or TLS to exist. The include-path logic is also environment-sensitive because it relies on `WIND_BASE`.

## Test/build signals
Driver tests for `-mvthreads` versus default AE builds and compile/link tests that confirm no RTP-specific libraries or startfiles are requested are the best signal. TLS execution is not relevant because the configuration explicitly disables it.
