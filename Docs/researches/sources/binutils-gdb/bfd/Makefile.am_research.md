# Research: sources/binutils-gdb/bfd/Makefile.am

Source group: `group-000084-56074428505b`
Grouped report: `Docs/researches/groups/group-000084-56074428505b_research.md`

## `sources/binutils-gdb/bfd/Makefile.am`
- Purpose: authoritative Automake source for building `libbfd`, generated headers, generated backend sources, docs, and install layout for the `bfd` subtree.
- Important configuration: `INSTALL_LIBBFD` toggles installed vs `noinst` `libbfd.la`; `PLUGINS` adds `plugin-api.h` and `LIBDL`; `ZLIB`/`ZLIBINC` and `ZSTD_*` wire compression deps; `WORDSIZE`, `BFD_BACKENDS`, `BFD_MACHINES`, `TDEFAULTS`, `HAVEVECS` come from `configure`.
- Important symbols/lists: `BFD32_LIBS`, `BFD64_LIBS`, `ALL_MACHINES`, `BFD32_BACKENDS`, `BFD64_BACKENDS`, `OPTIONAL_BACKENDS` define the object graph; `BUILD_CFILES`/`BUILD_HFILES` enumerate generated sources like `elf32-riscv.c`, `peigen.c`, `targmatch.h`, `bfdver.h`.
- Generation flow: many backends are template-expanded via `sed` from `elfnn-*.c`, `peXXigen.c`, and `elfxx-target.h`; `bfd.h`, `libbfd.h`, and `libcoff.h` are regenerated from source/comments using `doc/chew` and `doc/header.sed`; `ofiles` deduplicates configured object lists before linking `libbfd.la`.
- Dependencies/integration: links against `../libsframe/libsframe.la`, optional `libdl`, zlib, zstd; includes shared config from `../include`, `config.bfd`, `configure.host`, `development.sh`, and `doc/local.mk`.
- Risks: the build is heavily macro- and codegen-driven, so adding/removing a backend requires updating multiple parallel lists; `Makefile.am` and generated headers must stay synchronized; target-specific exceptions like `coff-tic4x.lo`/`coff-tic54x.lo` disabling `-Werror` indicate fragile legacy codepaths.
- Study notes: this file is the best index for which CPU/backend sources exist and which are generated versus hand-written.
