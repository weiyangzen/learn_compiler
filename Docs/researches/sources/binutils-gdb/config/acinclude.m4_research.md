# Research: sources/binutils-gdb/config/acinclude.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/acinclude.m4`
Purpose: legacy Cygnus/GNU top-level macro bundle for cross-compiler discovery, sibling-library path discovery, endian detection, and libgcc location export.

Important symbols/configuration: `CYG_AC_PROG_{C,CXX}_CROSS`, `CYG_AC_PROG_{GCC,GXX}_WORKS`, `CYG_AC_PATH_*`, `CYG_AC_C_ENDIAN`, `CYG_AC_PATH_LIBGCC`; exports `CC`, `CXX`, `CFLAGS`, `CXXFLAGS`, `BFDLIB`, `LIBERTY`, `OPCODESLIB`, `DEJAGNU*`, `INTL*`, `ILU*`, `ENDIAN`, `LIBGCC`. Dependencies: Autoconf 2.1x-era macros, shell tools (`sed`, `pwd`), GNU compiler `--print-libgcc`, specific tree layouts for `bfd`, `libiberty`, `opcodes`, `intl`, `dejagnu`, `ilu`. Integration role: feeds generated `configure` scripts with build-tree library/include search paths and cross-tool validation. Risks/study notes: highly path-layout-dependent; compiler “works” tests assume old GCC installation contents (`specs`, `cpp`, `cc1plus`, `libstdc++.a`) and can reject valid modern toolchains; C compiler check still looks for C++ artifacts; many `AC_TRY_*`/non-cached decisions are obsolete; ILU/DejaGnu probes are very legacy.
