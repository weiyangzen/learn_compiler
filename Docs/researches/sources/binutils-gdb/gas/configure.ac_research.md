# Research: sources/binutils-gdb/gas/configure.ac

Source group: `group-000208-d09d4e97c376`
Grouped report: `Docs/researches/groups/group-000208-d09d4e97c376_research.md`

## `sources/binutils-gdb/gas/configure.ac`
- Purpose: top-level Autoconf recipe for `gas`; selects target/backend configuration, emits `config.h`, `Makefile`, generated include shims, and platform-specific init files.
- Important configuration: `--enable-targets`, `--enable-checking`, `--enable-leak-check`, compressed debug defaults, x86 TLS checking, ELF `STT_COMMON`, default SFrame generation, GNU build notes, MIPS Loongson3 LLSC fix, x86 used-note generation, RISC-V attributes, and `--with-cpu`.
- Target integration: sources `configure.tgt` per canonical target, derives `target_cpu_type`, `obj_format`, `te_file`, `emulations`, `extra_objects`, and target macros like `DEFAULT_ARCH`, `MIPS_*`, `DEFAULT_RISCV_*`, `TARGET_*`.
- Dependencies: binutils/BFD macro layer (`version.m4`, `development.sh`, `AM_ZLIB`, `AC_ZSTD`, `BFD_BINARY_FOPEN`), libtool, gettext, yacc/lex, and per-target config files under `config/`.
- Build products: generates wrapper headers `targ-cpu.h`, `obj-format.h`, `targ-env.h`, `itbl-cpu.h`, optionally `cgen-desc.h`; these are central to later compilation-unit indirection.
- Risks: target behavior is heavily compile-time-default driven, so feature changes can silently alter assembler output defaults across arches; MIPS/RISC-V/x86 paths are especially policy-rich.
- Study notes: read this alongside `configure.tgt` and per-target `config/tc-*.c`/`obj-*.c` to understand how one canonical target expands into parser, object-format, emulation, and debug-feature behavior.
