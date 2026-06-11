# Research: sources/binutils-gdb/bfd/acinclude.m4

Source group: `group-000084-56074428505b`
Grouped report: `Docs/researches/groups/group-000084-56074428505b_research.md`

## `sources/binutils-gdb/bfd/acinclude.m4`
- Purpose: local Autoconf macro definitions specific to BFD configuration.
- Important macros: `BFD_BINARY_FOPEN` defines `USE_BINARY_FOPEN` for DOS/Windows-like hosts; `BFD_CC_FOR_BUILD` derives `CC_FOR_BUILD` and probes `EXEEXT_FOR_BUILD`; `AM_INSTALL_LIBBFD` controls whether `libbfd` and headers are installed and computes cross-host install directories.
- Dependencies/integration: relies on `AC_CANONICAL_TARGET`, `cross_compiling`, `ACX_NONCANONICAL_HOST`, and `ACX_NONCANONICAL_TARGET`; values are later consumed by `Makefile.am`/`Makefile.in`.
- Risks: host/target tuple logic directly affects installation paths and binary-opening semantics, so incorrect canonicalization can break cross builds or install layout; `CC_FOR_BUILD=gcc` fallback may be wrong on non-GCC build hosts.
- Study notes: this is the smallest, most BFD-specific layer of the configure stack and explains where several Makefile substitutions come from.
