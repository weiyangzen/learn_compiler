# Research: sources/binutils-gdb/ltgcc.m4

Source group: `group-000530-77243d034e01`
Grouped report: `Docs/researches/groups/group-000530-77243d034e01_research.md`

## `sources/binutils-gdb/ltgcc.m4`

Purpose: Autoconf/libtool macro `_LT_LANG_GCJ_CONFIG([TAG])` that teaches libtool how to configure a GCJ-tagged compiler environment during `configure`. This copy is explicitly modified to compile/link tiny C test programs instead of Java, because libjava is not yet buildable at this stage.

Important symbols/configuration:
- `AC_DEFUN([_LT_LANG_GCJ_CONFIG], ...)`: exported macro entrypoint.
- `AC_REQUIRE([LT_PROG_GCJ])`: requires GCJ detection before running.
- `ac_ext=c`, `objext=o`: forces C test source/object conventions for probe steps.
- `lt_simple_compile_test_code`, `lt_simple_link_test_code`: minimal probe bodies used by downstream libtool tests.
- `_LT_TAG_COMPILER`, `_LT_COMPILER_BOILERPLATE`, `_LT_LINKER_BOILERPLATE`: populate compiler/linker capability state for the tag.
- `GCC=yes`, `compiler=$CC`, `_LT_TAGVAR(compiler, $1)=$CC`: makes the GCJ tag reuse the current C compiler command path/args for probing.
- `_LT_TAGVAR(archive_cmds_need_lc, $1)=no`: hard-codes that this toolchain does not need explicit `-lc` insertion.
- Ordered capability probes under `if test -n "$compiler"`:
  `_LT_COMPILER_NO_RTTI`, `_LT_COMPILER_PIC`, `_LT_COMPILER_C_O`, `_LT_COMPILER_FILE_LOCKS`, `_LT_LINKER_SHLIBS`, `_LT_LINKER_HARDCODE_LIBPATH`, then `_LT_CONFIG($1)`.

Dependencies:
- Heavy dependence on libtool M4 internals: `_LT_TAGVAR`, `_LT_CC_BASENAME`, `_LT_CONFIG`, compiler/linker probe macros, and Autoconf language save/restore APIs.
- Depends on `LT_PROG_GCJ` and ambient `CC`/`GCJ` variables from configure-time environment.

Integration role:
- Feeds tagged compiler configuration into generated `libtool` script output.
- Bridges the GCJ language tag into a bootstrap phase where only C probing is safe, which is relevant for staged binutils/gdb + libjava builds.

Risks:
- The comment warns macro ordering is semantically fragile; reordering probe macros can silently break generated libtool behavior.
- It temporarily conflates GCJ configuration with C compiler probing; if `CC` and actual GCJ behavior diverge materially, tag results may be inaccurate.
- Final compiler tag value is reset to `${GCJ-gcj}` after probing, so debugging requires tracking both probe-time `CC` and emitted tag-time `GCJ`.

Study notes:
- Treat this as bootstrap glue, not general GCJ support logic.
- The key local customization is the forced C probing path; that is the most repository-specific behavior in this file.
