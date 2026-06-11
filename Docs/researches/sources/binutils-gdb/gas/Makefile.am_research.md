# Research: sources/binutils-gdb/gas/Makefile.am

Source group: `group-000170-3dd9ee4e9060`
Grouped report: `Docs/researches/groups/group-000170-3dd9ee4e9060_research.md`

## `sources/binutils-gdb/gas/Makefile.am`
Primary Automake source for GNU assembler (`gas`). It defines how `as-new` and auxiliary outputs are built, which target-specific source files participate, how generated parsers/scanners/docs/manpages are produced, how DejaGnu tests run, and how staged bootstrap comparisons work.

Important symbols/configuration:
- High-level Automake setup: `AUTOMAKE_OPTIONS`, `ACLOCAL_AMFLAGS`, `SUBDIRS = po`.
- Target-driven source selection via configured substitutions:
  - `TARG_CPU_C/O/H`, `OBJ_FORMAT_C/O/H`, `TARG_ENV_H`, `ATOF_TARG_C/O`.
- Core source inventories: `GAS_CFILES`, `HFILES`, huge `TARGET_CPU_CFILES/HFILES`, object-format and emulation file lists.
- Build flags:
  - `ZLIB`, `ZLIBINC`, `AM_CFLAGS`, `AM_CPPFLAGS`, `GASLIBS`.
  - `YACC` and `LEX` prefer in-tree `../bison/bison` and `../flex/flex` if present.
- Main program: `noinst_PROGRAMS = as-new`; link inputs are `as_new_LDADD`.
- Generated parser/lexer rules for M68K, Blackfin, RL78, RX, LoongArch, and `itbl`.
- Test integration:
  - `check-DEJAGNU`, `site.exp`, `development.exp`, `RUNTESTFLAGS`.
- Install logic:
  - `install-exec-bindir` installs transformed `as-new`.
  - `install-exec-tooldir` links or copies tool-prefixed `as`.
- Maintenance/bootstrap:
  - `bootstrap`, `stage1/2/3`, `comparison`, `de-stage*`.
- Documentation/manpage:
  - `include doc/local.mk` delegates additional doc rules.

Dependencies/integration:
- Depends heavily on configure substitutions such as `@target_cpu_type@`, `@obj_format@`, `@te_file@`, `@atof@`, `@OPCODES_LIB@`, `@zlibdir@`.
- Links against `../bfd/libbfd.la`, `../libiberty/libiberty.a`, and opcodes library.
- Pulls generated headers/tables from `../opcodes`, especially i386 and CGEN descriptors.
- Uses Automake helpers like `YLWRAP`, plus DejaGnu, yacc, lex, texinfo, pod toolchain.

Risks:
- This file is the source of truth for many generated artifacts; drift from generated files can cause confusing rebuild behavior.
- Target selection is string-substitution based; a misconfigured `target_cpu_type`, `obj_format`, `te_file`, or `atof` breaks source resolution.
- Parser/lexer regeneration relies on maintainer tooling and wrapper scripts; non-maintainer builds intentionally avoid some regeneration.
- Install rules use hard links with fallback copies for `tooldir` binaries; platform-specific link semantics matter.

Study notes:
- Read this as the build topology for gas: generic assembler core + one configured CPU backend + one configured object format + optional generated parsers/docs/tests.
- The long file lists are effectively the ABI/build surface for backend coverage.
- The custom bootstrap/comparison targets are unusual and worth noting if studying reproducibility or stage-to-stage determinism.
