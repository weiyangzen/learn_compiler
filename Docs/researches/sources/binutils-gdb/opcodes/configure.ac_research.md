# Research: sources/binutils-gdb/opcodes/configure.ac

Source group: `group-000540-33465129ca22`
Grouped report: `Docs/researches/groups/group-000540-33465129ca22_research.md`

## `sources/binutils-gdb/opcodes/configure.ac`
- Purpose: Autoconf entrypoint for the `opcodes` subdirectory. It generates `configure`, `config.h`, and `Makefile` rules, and decides which architecture-specific opcode/disassembler objects are built into `libopcodes`.
- Important configuration: `AC_CANONICAL_TARGET`, `AC_DISABLE_SHARED`/`LT_INIT`, `--enable-checking`, `--enable-targets`, and `--enable-cgen-maint`. `BFD_MACHINES` and `archdefs` are computed from `$target`, optional secondary targets, and `../bfd/config.bfd`.
- Dependencies: pulls versioning from `../bfd/version.m4`; sources host/build policy from `../bfd/development.sh`, `../bfd/configure.host`, and `../bfd/config.bfd`; links against `libbfd`, `libiberty`, `libintl`, and optionally `libm`; gettext and libtool are part of the build path.
- Integration role: this file is the build-time router for the whole opcodes library. The long `case` over `bfd_*_arch` names determines which `.lo` files exist for a given configured target, including CR16 and CRIS objects in this work item.
- Risks: shared-library handling uses shell/sed inspection of `../libiberty/Makefile`, which is fragile; architecture enablement is encoded as a large manual case table; linker `--as-needed` probing assumes GNU-like `ld --help` output. The `AC_CACHE_CHECK` for `sigsetjmp` names cache var `gdb_cv_func_sigsetjmp` but assigns/tests `bfd_cv_func_sigsetjmp`, which weakens caching and is easy to misread.
- Study notes: the file distinguishes “all targets” vs selected targets, appends common CGEN support files only when needed, and deduplicates both object lists and `-DARCH_*` flags before substitution.
