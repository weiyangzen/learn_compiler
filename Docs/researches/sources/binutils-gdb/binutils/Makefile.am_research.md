# Research: sources/binutils-gdb/binutils/Makefile.am

Source group: `group-000154-aadc342d3636`
Grouped report: `Docs/researches/groups/group-000154-aadc342d3636_research.md`

## `sources/binutils-gdb/binutils/Makefile.am`
- Purpose: primary Automake source for the `binutils/` directory; defines programs, generated sources, build flags, install behavior, tests, and documentation hooks.
- Important symbols/configuration: `bin_PROGRAMS`, `noinst_PROGRAMS`, `RENAMED_PROGS`, `TOOL_PROGS`, `AM_CPPFLAGS`, `AM_CFLAGS`, `BFDLIB`, `OPCODES`, conditional `LIBCTF`, `LIBSFRAME`, `CC_FOR_TARGET`, `BUILD_*` feature toggles, and generated parser/header lists in `BUILT_SOURCES`.
- Dependencies: heavily tied to `bfd`, `opcodes`, `libctf`, `libsframe`, `libiberty`, gettext, zlib/zstd, debuginfod, msgpack, yacc/lex outputs, and DejaGNU. `readelf` and `objdump` have extra per-tool link flags; `sysinfo`/`bin2c` are built with `CC_FOR_BUILD`.
- Integration role: this file assembles nearly all user-facing binutils binaries (`ar`, `objdump`, `readelf`, `addr2line`, `windres`, etc.), generates parser code, wires tests/docs, and installs compatibility renames and `tooldir` hardlinks.
- Risks/study notes: manual custom rules override Automake defaults for warning suppression and extra compile flags; generated-source ordering matters (`sysinfo.h`, parser headers, `sysroff.c`); installation is nontrivial because `nm-new`/`strip-new`/`cxxfilt` are renamed at install time.
