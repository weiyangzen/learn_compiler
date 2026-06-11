# Research: sources/binutils-gdb/config/acx.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/acx.m4`
Purpose: shared utility macros for Canadian cross builds, tool discovery, target-tool lookup, language frontend detection, compare behavior, and packaging metadata.

Important symbols/configuration: noncanonical triplet macros, `GCC_TOPLEV_SUBDIRS`, `NCN_STRICT_CHECK_{,TARGET_}TOOLS`, `ACX_TOOL_DIRS`, `ACX_CHECK_INSTALLED_TARGET_TOOL`, `ACX_PROG_GNAT`, `ACX_PROG_CARGO`, `ACX_PROG_GDC`, `ACX_PROG_CMP_IGNORE_INITIAL`, `ACX_PKGVERSION`, `ACX_BUGURL`, `ACX_CHECK_CYGWIN_CAT_WORKS`. Dependencies: canonical triplets, GCC `BASE-VER`, `pkg`/path layout conventions, `grep`, `cmp`, `sysctl`, compiler drivers, optional `with_build_time_tools`. Integration role: centralizes how top-level configure decides build/host/target subdirs and how it locates host/target tools consistently across bootstrap stages. Risks/study notes: many branches depend on subtle triplet equality; tool lookup intentionally prefers prefixed tools and build-time tool dirs; `AC_PROG_CPP_WERROR` overrides header-check behavior globally; several probes are shell-fragile but deliberate for old autoconf compatibility.
