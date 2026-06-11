# Research: sources/binutils-gdb/ld/configure.ac

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/configure.ac`
Purpose: Autoconf entrypoint for `ld`; it discovers host/target, toolchain features, libraries, defaults, and emits `config.h`, `Makefile`, and target/emulation build variables. Important knobs: `--with-sysroot`, `--enable-gold`, `--enable-got`, compressed-debug defaults, ELF hardening defaults (`relro`, `textrel-check`, `separate-code`, `rosegment`, execstack/RWX warnings), hash style, `libctf`, `jansson`, `xxhash`, and per-target emulation enumeration via `configure.tgt`/`config.bfd`. Dependencies/integration: pulls in `../bfd/version.m4`, `development.sh`, `configure.host`, `configure.tgt`, `config.bfd`, gettext, zlib/zstd, optional jansson/xxhash; it computes `EMUL`, `EMULATION_OFILES`, `EMULATION_LIBPATH`, test library paths, and many `DEFAULT_*` macros consumed by ld sources and generated emulation code. Risks/study: much linker behavior is compile-time defaulted here, so distro behavior differences often trace back to this file; target loop logic, `source_sh` of `emulparams/*.sh`, and `AC_DEFINE_UNQUOTED` defaults are the main control points.
