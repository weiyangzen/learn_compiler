# Research: sources/gcc/config/acx.m4

## Purpose
`acx.m4` provides GCC's broader top-level Autoconf utility layer for Canadian cross builds, tool discovery, version extraction, language front-end probing, and generic configure helpers.

## Important APIs/data structures
Important macros include `_GCC_TOPLEV_NONCANONICAL_*`, `ACX_NONCANONICAL_*`, `GCC_TOPLEV_SUBDIRS`, `NCN_STRICT_CHECK_TOOLS`, `NCN_STRICT_CHECK_TARGET_TOOLS`, `ACX_PATH_SEP`, `GCC_BASE_VER`, `ACX_TOOL_DIRS`, `ACX_HAVE_GCC_FOR_TARGET`, `ACX_CHECK_INSTALLED_TARGET_TOOL`, `AC_PROG_CPP_WERROR`, `ACX_PROG_GNAT`, `ACX_PROG_CARGO`, `ACX_PROG_A68`, `ACX_PROG_GDC`, `ACX_PROG_CMP_IGNORE_INITIAL`, `ACX_HEADER_*`, `ACX_PROG_LN`, `GCC_TARGET_TOOL`, `ACX_CHECK_PROG_VER`, `ACX_PKGVERSION`, `ACX_BUGURL`, and `ACX_CHECK_CYGWIN_CAT_WORKS`. Key outputs are noncanonical build/host/target names, subdir names, discovered tool paths, `do_compare`, and package metadata variables.

## Control flow
Macros here generally require canonical triples first, derive build/host/target subdirectory policy, then search for host or target-prefixed tools with fallback rules. Specialized probes compile or run short test programs to validate Ada, D, cargo, or header behavior. Other helpers normalize package version strings, bug URLs, or compare-tool capabilities.

## Dependencies
The file depends on Autoconf, canonical triplet machinery, shell path inspection, and various external compilers or binutils programs when the relevant macro is expanded.

## Integration points
This is a central support library for GCC's top-level configure scripts and generated makefiles, especially in bootstrap and cross-tool scenarios.

## Risks
Because it spans many concerns, small behavior changes here can affect tool selection, directory layout, or front-end enablement across the build. Canadian cross and prefixed-tool logic are especially sensitive to wrong canonical names.

## Test/build signals
Signals include correctly chosen `build_subdir`/`host_subdir`/`target_subdir`, discovered prefixed tools in configure logs, successful language probe results, and stable bootstrap compare behavior when `do_compare` is substituted.
